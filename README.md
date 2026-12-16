## 你好，我是 Gavin

我主要用 Python 做 AI 应用。最近在做两个工具，一个帮我查资料，一个帮我读代码。

### [DeepResearch Agent](https://github.com/ranxiao0218-afk/DeepResearch-Agent)　多智能体调研工具

输入一个问题，几个智能体会分头检索、写稿和审稿。我用 LangGraph 把这些步骤串起来。读报告时，点开引用能看到原文，翻回初稿能看到哪条新证据改变了结论。

**客服助手能直接替人回复吗？** 我用一组虚构的工单做了个例子。第一轮只查到了回复速度和错误数。第二轮追查出错的工单，发现 6 次错误里有 5 次涉及退款承诺。报告据此建议让 AI 写草稿，退款由人工确认。

[读这份示例报告](https://github.com/ranxiao0218-afk/DeepResearch-Agent/blob/main/examples/report.md) · [看 LangGraph 怎么决定是否补查](https://github.com/ranxiao0218-afk/DeepResearch-Agent/blob/main/deepresearch/engine.py#L86) · [查看测试](https://github.com/ranxiao0218-afk/DeepResearch-Agent/blob/main/tests/test_workflow.py)

### [Code Tutor](https://github.com/ranxiao0218-afk/code-tutor-dsh)　代码讲解插件

我给 DeepSeek Harness 写了个插件。贴一段代码，它会先讲输入和输出，再把关键语法放回原来的那一行解释。

比如 `logits[:, -1, :]` 这行，知道 `-1` 表示最后一项还不够。结合模型推理的上下文，就能讲清楚它取的是每个样本最后一个位置的词表分数，张量形状也从 `[batch, seq, vocab]` 变成了 `[batch, vocab]`。

[安装和用法](https://github.com/ranxiao0218-afk/code-tutor-dsh#安装) · [查看插件实现](https://github.com/ranxiao0218-afk/code-tutor-dsh/blob/main/index.js)

---

[Python 练习与笔记](https://github.com/ranxiao0218-afk/python-for-llm-learning) · [全部仓库](https://github.com/ranxiao0218-afk?tab=repositories)
