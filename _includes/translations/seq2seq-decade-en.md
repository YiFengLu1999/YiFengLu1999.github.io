In 2014, Seq2Seq used neural networks to translate one sentence into another. Looking back a decade later, Ilya noted what lasted: autoregression, large networks, and large datasets. LSTMs had given way to Transformers.

This short essay condenses my Notion notes on **the views expressed in his 2024 talk**. It is not a transcript. [1]

## What survived

Seq2Seq had a direct recipe. One LSTM read the source sentence into a vector. Another used that vector and the words generated so far to produce the translation, one step at a time. Training used paired source and target sentences. [2]

Autoregression means predicting each step from what came before. The architecture can change while this way of generating survives.

The original paper also reversed the source sentence. This shortened some input–output dependencies and made learning easier. **How we represent a problem can affect whether we learn to solve it.** That last sentence is my interpretation. [2]

## Where the next unit of compute goes

Ilya argued that expanding pretraining on existing internet data would encounter a limit: compute could keep growing, while available data was finite. This was not a claim that pretraining had become useless. [1]

He pointed to three directions. I understand them as follows:

- **Agents:** act, then learn from the outcome.
- **Synthetic data:** generate exercises, then check whether they help.
- **Inference-time compute:** spend more computation while answering a question.

For me, all three raise the same question: can additional computation produce additional information? Generating more text alone cannot guarantee it.

## Does another attempt make an answer more reliable?

<div id="question-self-correction-en" class="question-anchor"></div>

The Q&A in my notes discusses reasoning and self-correction as possible ways to reduce hallucinations. [1] My follow-up question is: **how does a model know its revision is better?**

Executing code or checking a known answer provides relatively clear feedback. Open-ended questions often lack that judge. A model can also revise a correct answer into a wrong one, or repeat an error more coherently.

SCoRe demonstrated that reinforcement learning could improve self-correction on math and coding tasks. [3] This is relevant background that predates the talk; it does not establish reliable correction on general factual questions. The question to track is which feedback and training make revisions consistently improve accuracy.

[Follow this in the question notebook →]({{ '/ilya/questions/' | relative_url }}#self-correction)

## References

1. Ilya Sutskever, NeurIPS 2024 Test of Time talk. [Event page](https://neurips.cc/virtual/2024/test-of-time/105032) · [Recording](https://www.youtube.com/watch?v=WQQdd6qGxNs). Condensed from my Notion study notes; the views are paraphrased, not checked word for word against the recording.
2. Sutskever, Vinyals & Le (2014), [Sequence to Sequence Learning with Neural Networks](https://arxiv.org/abs/1409.3215). Original source for the model and source-sequence reversal.
3. Kumar et al. (2024), [Training Language Models to Self-Correct via Reinforcement Learning](https://arxiv.org/abs/2409.12917). Background added here, not an Ilya recommendation; the discussion uses the abstract.
