---
layout: post
bilingual: true
translation_en: translations/seq2seq-decade-en.md
title: "Seq2Seq 十年：计算还能花在哪里？"
title_en: "A Decade of Seq2Seq: Where Should Compute Go Next?"
subtitle: "Ilya 在 NeurIPS 2024 的回望与判断"
subtitle_en: "Notes on Ilya’s NeurIPS 2024 Test of Time talk"
date: 2026-11-08
author: YifengLu
catalog: true
ilya_id: seq2seq-decade
ilya_type: lecture
tags:
    - 学习笔记
    - 语言模型
---

2014 年，Seq2Seq 用神经网络把一句话翻译成另一句话。十年后，Ilya 回看这项工作：LSTM 已让位于 Transformer，自回归、大网络、大数据却留了下来。

这篇短文整理自我的 Notion 笔记，讨论的是 **2024 年演讲中的判断**，不是逐字稿。[1]

## 留下了什么

Seq2Seq 的做法很直接：一个 LSTM 读入原句，将它编码为向量；另一个 LSTM 根据这个向量和已经生成的词，逐步写出译文。训练使用成对的原句与译文。[2]

这里的自回归，就是每一步接着前面的结果预测。架构可以换，这种生成方式可以保留。

原论文还有一个小技巧：倒着输入原句。它让部分输入与输出之间的依赖更短，训练因此更容易。**表示同一个问题的方式，会影响我们能否学会它。** 最后这句是我的理解。[2]

## 下一份计算，花在哪里

Ilya 判断，依赖现有互联网数据不断扩大预训练的方式会碰到边界：计算可以继续增加，可用数据却有限。这不等于预训练失去价值。[1]

他提到三个方向。我的理解是：

- **智能体**：让模型行动，从结果中得到反馈。
- **合成数据**：让模型生成练习，再检验练习是否有用。
- **推理时计算**：把更多计算花在回答问题的过程里。

三者都把问题推向同一处：新增的计算，能否带来新增的信息？多生成文字本身并不能保证这一点。

## 多想一次，能否更可靠

<div id="question-self-correction-zh" class="question-anchor"></div>

笔记中的问答提到，推理与自我纠错可能帮助减少幻觉。[1] 我想继续追问的是：**模型凭什么知道自己改对了？**

能执行代码、核对答案时，反馈比较明确。开放问题往往没有这样的裁判。模型也可能把正确答案改错，或者更有条理地重复错误。

SCoRe 已在数学与代码任务上展示了强化学习改善自我纠错的结果。[3] 这是相关背景，早于这场演讲；它并不证明一般事实问题上的可靠纠错。值得追踪的是：什么反馈、什么训练，能让修改稳定地提高正确率？

[在开放问题页继续追踪 →]({{ '/ilya/questions/' | relative_url }}?lang=zh#self-correction)

## 参考

1. Ilya Sutskever，NeurIPS 2024 Test of Time 演讲。[活动页](https://neurips.cc/virtual/2024/test-of-time/105032) · [录像](https://www.youtube.com/watch?v=WQQdd6qGxNs)。本文压缩整理自我的 Notion 学习笔记；观点为转述，未逐字校对录像。
2. Sutskever, Vinyals & Le（2014），[Sequence to Sequence Learning with Neural Networks](https://arxiv.org/abs/1409.3215)。模型与输入反转的原始论文。
3. Kumar et al.（2024），[Training Language Models to Self-Correct via Reinforcement Learning](https://arxiv.org/abs/2409.12917)。本站补充背景，非 Ilya 推荐；此处依据论文摘要。
