---
title: "How Much KV Cache Does Microsoft Aion 1.0 Instruct Need for 32K Tokens?"
description: "Calculate the KV cache budget for Aion’s 28 layers, then reproduce a PyTorch result where the same 8K positions keep between 392 and 896 MiB of storage alive."
publishdate: 2026-12-26
attribution: "Wilson Wu"
tags: [ai,microsoft,windows,aion,llm,kv-cache,inference,pytorch,python]
---

![A ribbon of blue tokens passes through attention layers above a laptop, with the sliding window highlighted in orange](1-aion-instruct.png)

Take an 8,192-token prompt. Feed it to a local model all at once, then try again in eight chunks of 1,024 tokens. Once the last token is in, would you expect the two KV caches to take up the same amount of memory?

I tried this on a CPU using the cache layout of Microsoft Aion 1.0 Instruct. The tensor shapes matched across all 28 layers. Yet the first run kept **896 MiB** of backing storage alive and the second kept **475.918 MiB**. Then I tried a third split, 8,191 tokens followed by just one. The number dropped to **392 MiB**.

The experiment runs only the cache update code in Hugging Face Transformers. It needs no model weights. To see why all three numbers make sense, it helps to look at the model Microsoft is bringing to Windows.

## A smaller model with room for longer prompts

In November, Microsoft [outlined the transition from Phi Silica to Aion](https://devblogs.microsoft.com/foundry-on-windows/aion-instruct-local-ai-windows-gpu/) for on-device language processing in Windows. Phi Silica has 3.8 billion parameters and accepts up to 3.5K input tokens. Its successor, Aion 1.0 Instruct, has 2.3 billion parameters and raises the input limit to 32K.

According to [Microsoft’s migration notes](https://learn.microsoft.com/en-us/windows/ai/apis/phi-silica), the December 2026 rollout to Windows Insiders is gradual. Both models can be present on a device, with a controlled feature rollout determining which one is active. Microsoft plans to move retail devices to Aion in January 2027.

Consider an app that summarizes email on a laptop. Where it once had to split a long thread into sections and summarize each one, it might now fit the entire conversation into a single request. The app still shares the machine with everything else the user has open. The parameter count has gone down, but how much memory will that longer prompt take?

> Microsoft’s [model card](https://huggingface.co/microsoft/Aion-1.0-Instruct-2.3B) describes further optimizations for the version that ships with Windows. The capacity estimates here use the public model configuration. The experiments cover one specific Transformers implementation. Memory use and latency on a Windows device need separate measurements.

## Only seven layers attend directly to the entire history

In my [earlier post on KV caching](/blog/2025/kv-cache-in-llm/), I covered how a decoder reuses the keys and values of earlier tokens. A common way to size that cache is to multiply the cost per position by the sequence length and then by the layer count. That assumes every layer keeps the same amount of history.

Look at `layer_types` in Aion’s [config.json](https://huggingface.co/microsoft/Aion-1.0-Instruct-2.3B/blob/f0323e118c5b811e53e48601a887d40d00e4acf9/config.json). Counting from one, layers **3, 4, 5, 10, 14, 16 and 17** use full attention. The other 21 use sliding-window attention with a window of 2,048 positions.

![The order of Aion’s 28 layers. Seven attend to the full prefix and 21 attend to the most recent 2,048 positions](2-layer-map.png)

Suppose the opening line of an email says “The contract ID is A-317.” The question asking for that ID appears at position 8,192. At that point a sliding layer can attend directly to positions 6,145 through 8,192. A full layer can still look back at the opening line. Later sliding layers can also use information that earlier layers have already passed forward.

**The 2K window limits direct access within an individual sliding layer.** Whether the model can actually retrieve the right ID is a good question for a long-document test.

The two types of layers also handle position differently. The full layers use YaRN with a scaling factor of 16 over an original range of 2,048 positions. The sliding layers use standard rotary position embeddings (RoPE). For the KV budget, the quantities we need are the number of positions each layer keeps and the width of each position.

## Where the 1,064 MiB estimate comes from

Assume a single sequence with 16-bit floating-point keys and values. I use 1K for 1,024 positions and 1 MiB for 1,048,576 bytes.

Aion uses grouped-query attention (GQA). Every three query heads share a pair of key and value heads, giving 24 query heads and eight KV heads. In [Microsoft’s implementation](https://huggingface.co/microsoft/Aion-1.0-Instruct-2.3B/blob/f0323e118c5b811e53e48601a887d40d00e4acf9/modeling_aion_instruct.py), both the key and the value projections have a width of `8 × 128 = 1,024`. Two details matter for the calculation.

* Use **eight KV heads** in the cache formula. Plugging in the 24 query heads would triple the estimate.
* Read `head_dim = 128` directly from the configuration. Dividing the hidden size of 2,048 by 24 would not even give an integer.

Together, K and V cost 4 KiB per position per layer.

```text
2 (K, V) × 8 (KV heads) × 128 (head_dim) × 2 bytes = 4 KiB
```

For a sequence of length `T`, budget for up to 2,048 positions per sliding layer and the entire prefix per full layer.

```text
KV(T) = 4 KiB × [7 × T + 21 × min(T, 2048)]

T = 32768
  7 × 32768 × 4 KiB =   896 MiB
 21 ×  2048 × 4 KiB =   168 MiB
                       ---------
                      1,064 MiB
```

Now keep the same head count, dimensions and precision, but give all 28 layers full attention. That hypothetical model would need 3,584 MiB. Aion’s hybrid layout cuts the 32K budget by **70.3%** against that baseline. This calculation tells us nothing about the size of Phi Silica’s cache.

![Estimated 16-bit KV capacity for one sequence. Beyond 2K, another 1K costs 28 MiB for Aion and 112 MiB for the all-full baseline](3-kv-budget.png)

The bend in the blue line is the useful part. Each additional 1K costs 112 MiB up to the 2K mark, then just 28 MiB. Extending an email thread from 8K to 16K takes the budget from 392 to 616 MiB. All 224 extra MiB come from the seven full layers.

That accounts for the 392 MiB in the opening experiment. How did the single 8K update end up at 896 MiB, exactly what we would expect if all 28 layers used full attention?

## What a sliding window leaves in memory

In Aion’s public forward pass, enabling caching without supplying an existing cache creates a `DynamicCache(config=self.config)`. I followed that path into [DynamicSlidingWindowLayer.update()](https://github.com/huggingface/transformers/blob/v5.9.0/src/transformers/cache_utils.py#L190-L241) in Transformers 5.9.0, the version listed in the model configuration. Two operations explain the results.

1. Concatenate the retained keys with the new keys, and do the same for the values. The attention computation for this call gets the concatenated tensors.
2. Keep a slice of up to the last **2,047** positions for the next call. When the next call adds a single token, its position brings the total to 2,048.

Step two uses [basic slicing in PyTorch](https://docs.pytorch.org/docs/2.10/tensor_view.html). A slice is a view that shares [storage](https://docs.pytorch.org/docs/2.10/storage.html) with its base tensor. Even if the variable holding the original tensor goes out of scope, the view in the cache keeps that storage alive.

![One sliding layer retains a view of 2,047 positions in each run. The backing storage holds 8,192, 3,071 or 2,048 positions depending on the final update](4-storage-views.png)

Look at the top bar first. Writing 8,192 positions at once takes 32 MiB for K and V together. The view spans just the last 2,047 positions, or 7.996 MiB of elements. The first 6,145 positions are inaccessible through that view, but the full 32 MiB allocation is still there.

In the middle bar, the eighth update starts with 2,047 retained positions and appends 1,024. That gives the new allocation a length of 3,071 positions, or 11.996 MiB. In the last bar the final update adds just one position, leaving 2,048 positions of backing storage, or 8 MiB.

The bars combine the capacity of all KV heads and scale with position count. The actual slice runs along the sequence dimension of each head.

## Reproduce the experiment without downloading the weights

I ran this on CPU with Python 3.12.11, PyTorch 2.10.0 and Transformers 5.9.0. Start in an empty directory with a fresh virtual environment. The only file we need from Microsoft’s model repository is a pinned copy of its configuration.

```bash
python -m pip install "torch==2.10.0" "transformers==5.9.0"
rev=f0323e118c5b811e53e48601a887d40d00e4acf9
curl -fL "https://huggingface.co/microsoft/Aion-1.0-Instruct-2.3B/raw/$rev/config.json" -o config.json
```

Save the following as `probe.py` and run `python probe.py`. The script builds the same mix of cache layers as Aion and supplies zeros in place of the keys and values each layer would produce. The first pair of numbers covers layer 1, a sliding layer. The second covers all 28 layers.

```python
import json
from pathlib import Path

import torch
from transformers import DynamicCache, PreTrainedConfig

c = json.loads(Path("config.json").read_text())
cfg = PreTrainedConfig(
    num_hidden_layers=c["num_hidden_layers"],
    layer_types=c["layer_types"],
    sliding_window=c["sliding_window"],
)
MiB = 1024**2

def sizes(layers):
    tensors = [t for layer in layers for t in (layer.keys, layer.values)]
    logical = sum(t.numel() * t.element_size() for t in tensors)
    stores = [t.untyped_storage() for t in tensors]
    unique = {s.data_ptr(): s.nbytes() for s in stores}
    return logical / MiB, sum(unique.values()) / MiB

def probe(chunks):
    cache = DynamicCache(config=cfg)
    for n in chunks:
        shape = (1, c["num_key_value_heads"], n, c["head_dim"])
        k = torch.zeros(shape, dtype=torch.bfloat16, device="cpu")
        v = torch.zeros_like(k)
        for i in range(len(cache.layers)):
            cache.update(k, v, i)
    return sizes(cache.layers[:1]), sizes(cache.layers)

for chunks in ([8192], [1024] * 8, [8191, 1]):
    print(chunks, *probe(chunks))
```

Each pair reports the logical size of the tensor elements followed by the size of their backing storage, both in MiB. The code counts each CPU storage allocation once using its starting address.

| Update pattern | Sliding layer, logical | Sliding layer, storage | All layers, logical | All layers, storage |
| --- | ---: | ---: | ---: | ---: |
| 8,192 at once | 7.996 | 32.000 | 391.918 | 896.000 |
| Eight chunks of 1,024 | 7.996 | 11.996 | 391.918 | 475.918 |
| 8,191 followed by 1 | 7.996 | 8.000 | 391.918 | 392.000 |

There is one small discrepancy left. The logical size of 391.918 MiB is **84 KiB** short of our 392 MiB budget. Each of the 21 sliding layers retains one fewer position than the full window capacity, and `21 × 4 KiB = 84 KiB`.

**Could we save 504 MiB just by sending the last token separately?** At the final snapshot, yes. But try `print(probe([8191]))`. Before that last update, the third run already held 895.891 MiB across all layers. The old and new allocations can also coexist briefly during concatenation. This experiment measures storage still referenced by the cache after an update. It leaves out peak process memory, device memory and time to first token.

Now try `print(probe([8192, 1]))` to simulate a single decoding step after an 8K prompt. Backing storage drops from 896 MiB to **392.027 MiB**. The extra 28 KiB relative to the last row in the table comes from the seven full layers retaining one more position each.

## What I would test in a Windows email app

I would start with 2K, 8K and 16K email threads and move one key fact between the beginning, middle and end of each thread. Then I would add a wrinkle. The first message schedules a release for Friday. A later reply moves it to the following Monday. Ask the model for the final date and the sentence that supports it. That separates finding a relevant sentence from recognizing which decision superseded the other.

On the target hardware, I would use [Microsoft’s Aion preview sample](https://github.com/microsoft/Aion-Instruct-Preview-Sample) or the app itself to check model behavior. For performance, I would measure at three points.

* **While processing the prompt**, record peak memory and time to first token. Can the device handle the input, and how long does the user wait?
* **During single-token decoding**, check whether memory use falls and whether the generation rate is acceptable.
* **After the session ends**, open the next thread and watch for continued memory growth. Check whether the app is accidentally retaining an earlier session.

If the app relies on exact string matches in Phi Silica output, rerun the parser tests. Microsoft calls out output changes and invisible watermarking in its migration guidance. Custom LoRA adapters also need retraining for Aion.

## One more question to ask when profiling

Aion’s public configuration gives us a budget of **1,064 MiB** for one 32K sequence with 16-bit KV entries. When someone reports a very different memory figure, my first question is **when did you measure it?**

A snapshot just after a long prompt and another taken one decoding step later can differ by more than a factor of two in the cache implementation we tested.
