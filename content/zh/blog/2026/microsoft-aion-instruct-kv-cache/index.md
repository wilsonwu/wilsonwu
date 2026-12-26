---
title: "微软 Aion 1.0 Instruct 的 32K 上下文，到底需要多少 KV Cache？"
description: "从微软公开的 28 层配置推算 Aion 的 KV Cache 容量，再用 PyTorch 和 Transformers 复现同样 8K 输入为何占用 392 到 896 MiB 的底层存储。"
publishdate: 2026-12-26
attribution: "Wilson Wu"
tags: [ai,microsoft,windows,aion,llm,kv-cache,inference,pytorch,python]
---

![一串蓝色 token 穿过笔记本电脑上方的注意力层，橙色框标出当前滑动窗口](1-aion-instruct.png)

如果给一个本地模型喂进去 8,192 个 token，一次喂完，和分 8 次、每次喂 1,024 个，等最后一个 token 处理完，留下来的 KV Cache 会一样大吗？

我按微软 Aion 1.0 Instruct 的公开配置，在 CPU 上做了个小实验。两次写入结束后，28 层缓存里的张量形状完全相同。把这些张量引用的底层存储加起来，一次写完占 **896 MiB**，分 8 次写占 **475.918 MiB**。再改一下，先写 8,191 个，最后单独写 1 个，结果变成了 **392 MiB**。

我没有加载模型权重，实验只运行了 Hugging Face Transformers 的缓存更新代码。要理解这三个数字，得先看看微软给 Windows 换了一个什么样的模型。

## 从 Phi Silica 到 Aion，模型变小了，输入变长了

微软在 11 月公布了 [Windows 端侧语言模型的迁移计划](https://devblogs.microsoft.com/foundry-on-windows/aion-instruct-local-ai-windows-gpu/)。Phi Silica 有 38 亿参数，输入上限为 3.5K token。接替它的 Aion 1.0 Instruct 只有 23 亿参数，输入上限却提到了 32K。

按照 [Microsoft Learn 的迁移说明](https://learn.microsoft.com/en-us/windows/ai/apis/phi-silica)，2026 年 12 月是 Windows Insider 分批切换阶段。两款模型可以同时存在，实际启用哪一款取决于受控功能发布进度。微软计划在 2027 年 1 月向正式版设备推送 Aion。

对一款在本地整理邮件的应用来说，差别很直观。过去可能需要先把长邮件分段做摘要，现在有机会把完整的往来记录放进同一个请求。但应用和模型要共享一台电脑的资源。模型参数减少了，多出来的上下文又要占多少内存？

> 微软在 [Hugging Face 模型卡](https://huggingface.co/microsoft/Aion-1.0-Instruct-2.3B)中说明，Windows 随系统交付的版本还会做进一步优化。下文用公开模型计算容量，用指定版本的 Transformers 验证缓存行为。Windows 上的实际内存和延迟需要单独测量。

## 28 层里，只有 7 层会直接看完整段历史

之前在[深入理解 KV-Cache](/zh/blog/2025/kv-cache-in-llm/)里，我介绍过推理时如何复用历史 token 的 Key 和 Value。估算缓存大小时，通常把每个位置的开销乘以序列长度，再乘以层数。这个算法有个前提，所有层都保留同样长的历史。

打开 Aion 的 [config.json](https://huggingface.co/microsoft/Aion-1.0-Instruct-2.3B/blob/f0323e118c5b811e53e48601a887d40d00e4acf9/config.json)，找到 `layer_types`。从 1 开始编号，第 **3、4、5、10、14、16、17** 层用全局注意力（Full Attention），其余 21 层用滑动窗口注意力（Sliding Window Attention），窗口为 2,048。

![Aion 逐层分布图。7 层可以直接访问全部历史，21 层只关注最近 2,048 个位置](2-layer-map.png)

假设一封邮件的开头写着“合同编号是 A-317”，到第 8,192 个位置才问合同编号。此时滑窗层只能直接关注第 6,145 到 8,192 个位置。全局层仍可直接关注开头，后续滑窗层也可以利用前面各层已经传递过来的信息。**2K 限制的是单个滑窗层能直接看到的范围。** 具体能否答对编号，仍要用长文档测试。

两类层的位置编码也有区别。配置里的全局层使用 YaRN，将原始的 2,048 个位置按 16 倍扩展。滑窗层使用默认的旋转位置编码（RoPE）。算 KV 容量时，我们只需要知道每层要存多少个位置，以及每个位置有多宽。

## 32K 时的 1,064 MiB 是怎么算出来的？

这里按单条序列、K 和 V 都用 16 位浮点数估算。下文的 1K 表示 1,024 个位置，1 MiB 等于 1,048,576 字节。

Aion 采用分组查询注意力（GQA），24 个 Query 头共享 8 个 KV 头，每 3 个 Query 头共用一组 K 和 V。[微软的模型实现](https://huggingface.co/microsoft/Aion-1.0-Instruct-2.3B/blob/f0323e118c5b811e53e48601a887d40d00e4acf9/modeling_aion_instruct.py)里，K 和 V 的投影宽度都是 `8 × 128 = 1,024`。这里有两个很容易算错的地方。

* 缓存存的是 K 和 V，所以代入 **8 个 KV 头**。用 24 个 Query 头算，结果会放大 3 倍。
* 配置明确给出了 `head_dim = 128`。Aion 的 `hidden_size` 是 2,048，直接除以 24 连整数都得不到。

这样算下来，每层每个位置的 K 和 V 合计占 4 KiB。

```text
2 (K, V) × 8 (KV heads) × 128 (head_dim) × 2 bytes = 4 KiB
```

设当前有 `T` 个位置。给每个滑窗层预留最多 2,048 个位置，全局层则保留全部历史，得到下面的容量估算。

```text
KV(T) = 4 KiB × [7 × T + 21 × min(T, 2048)]

T = 32768
  7 × 32768 × 4 KiB =   896 MiB
 21 ×  2048 × 4 KiB =   168 MiB
                       ---------
                      1,064 MiB
```

如果保持 KV 头数、维度和精度不变，只把 28 层全部换成全局注意力，结果是 3,584 MiB。混合注意力在 32K 时把这笔预算降低了 **70.3%**。这里的对照组是一个假设的全局注意力版本，不能据此推算 Aion 相比 Phi Silica 节省了多少内存。

![单序列 16 位 KV 容量曲线。超过 2K 后，Aion 每增加 1K 只多用 28 MiB，假设的全局模型多用 112 MiB](3-kv-budget.png)

我更关心图里的拐点。前 2K 每多 1K 要加 112 MiB，之后只要加 28 MiB。比如把邮件从 8K 加到 16K，预算从 392 MiB 增加到 616 MiB。多出来的 224 MiB 全部来自 7 个全局层。

到这里，开头的实验里有一个数字对上了。那一次写入 8K 时，为什么恰好占了 28 层全局注意力才需要的 896 MiB？

## 滑动窗口裁掉了哪些数据？

在 Aion 公开实现的前向计算中，如果启用缓存且没有传入现成的缓存，模型会创建 `DynamicCache(config=self.config)`。我选取了模型配置里记录的 Transformers 5.9.0，跟进 [DynamicSlidingWindowLayer.update()](https://github.com/huggingface/transformers/blob/v5.9.0/src/transformers/cache_utils.py#L190-L241)，其中有两个关键动作。

1. 把上一次留下的 K、V 分别和本次新增的 K、V 拼接，供本轮注意力计算使用。
2. 从拼接结果的尾部切出最多 **2,047** 个位置，留给下一轮。下一次只输入一个 token 时，加上当前的位置，刚好凑成 2,048。

第二步用的是 PyTorch 的[基本切片](https://docs.pytorch.org/docs/2.10/tensor_view.html)。切片得到一个视图（view），它和原张量共享[底层存储](https://docs.pytorch.org/docs/2.10/storage.html)。即使原张量的变量已经出了作用域，只要缓存里的视图还引用这块存储，它就仍然占着空间。

![一个滑窗层的 K 和 V。三次写入都保留了 2,047 个位置的视图，其底层存储分别容纳 8,192、3,071 和 2,048 个位置](4-storage-views.png)

先只看图中第一条。一次写入 8,192 个位置，K 和 V 一共占 32 MiB。视图只留下最后的 2,047 个位置，按元素数算是 7.996 MiB。前面的 6,145 个位置已经不能通过这个视图访问，但底层那 32 MiB 仍然存在。

再看第二条。第八次写入之前，缓存中有 2,047 个历史位置，加上这次的 1,024 个，新拼出来的张量有 3,071 个位置，占 11.996 MiB。第三条的最后一次只写 1 个位置，底层存储刚好容纳 2,048 个位置，占 8 MiB。

这里的长条按位置数等比例绘制，合并展示所有 KV 头的容量。实际切片发生在每个头的序列维度上。

## 动手复现，整个实验无需下载模型权重

我用的是 Python 3.12.11、PyTorch 2.10.0 和 Transformers 5.9.0，在 CPU 上运行。建议在空目录和独立虚拟环境里执行。下面的命令从微软的模型仓库里只取一份固定版本的 JSON 配置。

```bash
python -m pip install "torch==2.10.0" "transformers==5.9.0"
rev=f0323e118c5b811e53e48601a887d40d00e4acf9
curl -fL "https://huggingface.co/microsoft/Aion-1.0-Instruct-2.3B/raw/$rev/config.json" -o config.json
```

将下面的代码保存为 `probe.py`，然后运行 `python probe.py`。这里直接构造与 Aion 相同的缓存层布局，用全零张量模拟每一层送入的 K 和 V。第一个返回值统计第 1 层，它是滑窗层。第二个返回值统计全部 28 层。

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

每个结果里的两个数分别表示张量元素占用的逻辑字节数和底层存储的字节数，均换算为 MiB。为了避免同一块存储被重复计算，代码按 CPU 存储的起始地址去重。

| 写入顺序 | 单个滑窗层的逻辑大小 | 单个滑窗层的底层存储 | 28 层逻辑大小 | 28 层底层存储 |
| --- | ---: | ---: | ---: | ---: |
| 一次写入 8,192 | 7.996 | 32.000 | 391.918 | 896.000 |
| 每次写 1,024，共 8 次 | 7.996 | 11.996 | 391.918 | 475.918 |
| 先写 8,191，再写 1 | 7.996 | 8.000 | 391.918 | 392.000 |

还有个小细节。三行的逻辑大小都是 391.918 MiB，和估算的 392 MiB 差了 **84 KiB**。正好是 21 个滑窗层各少留了一个位置，`21 × 4 KiB = 84 KiB`。

**把最后一个 token 单独送进去，真能省下 504 MiB 吗？** 如果只看最后一刻的存储，确实少了这么多。但在脚本末尾加上 `print(probe([8191]))`，就会看到第三组刚写完前 8,191 个位置时，底层存储已经占了 895.891 MiB。拼接时新旧存储还可能短暂共存。这里只测了更新结束后缓存还引用多少存储，无法据此判断进程峰值、设备显存或首个 token 的延迟。

反过来试一下也很有意思。运行 `print(probe([8192, 1]))`，模拟读完 8K 提示词后再追加一个位置。底层存储从 896 MiB 降到 **392.027 MiB**。相比表中第三组多出来的 28 KiB，正好来自 7 个全局层各多存的一个位置。

## 如果要把长邮件摘要搬到 Windows 本地

我会先准备同一批 2K、8K、16K 的邮件，把一条关键事实分别放在开头、中间和结尾。再加一组更接近真实邮件的样本，第一封约定周五上线，后面又有人把日期改到下周一。让模型提取最终上线日期和对应的原文，分别记录它是否找到了信息、是否采用了最新的决定。

在目标设备上，用[微软的 Aion 预览示例](https://github.com/microsoft/Aion-Instruct-Preview-Sample)或自己的应用验证模型行为。做性能测试时，我会把下面三个时刻分开记录。

* **读入提示词期间**，记录峰值内存和首个 token 的延迟，判断用户要等多久，设备能否承受这次输入。
* **开始逐个生成 token 后**，看缓存占用是否回落，以及后续生成速度能否接受。
* **会话结束后**，观察下一封邮件进入时内存是否继续增长，排查应用是否意外保留了上一轮会话。

如果旧程序对 Phi Silica 的输出做了严格的字符串匹配，还要回归测试解析逻辑。微软在迁移说明里特别提到了输出格式和不可见水印。已有的自定义 LoRA 也需要针对 Aion 重新训练。

## 总结

32K 这个数字给出了可用的上下文范围。按 Aion 的公开配置，为一条 32K 序列预留 16 位 KV 的容量，计算结果是 **1,064 MiB**。实际排查内存时，我会再问一句，**你是在长提示词刚读完时测的，还是在模型已经开始逐字回答后测的？**

对于本文验证的缓存实现，哪怕只相差一次更新，这两个时刻看到的数字也可能相差一倍以上。
