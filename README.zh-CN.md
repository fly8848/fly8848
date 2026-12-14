# fly8848

[English](README.md) | 中文

**我把 AI agent 放进混乱的真实工作流。**

不是 demo。我交付的工作流旁边坐着人、PDF、遗留 UI，还有从来不是为机器设计的 API，agent 得在这种环境里活下来。

## 案例

1. **Handoff：不丢线的 agent**
   一个 Paseo 插件，把正在跑的会话分叉成一个新会话，完整 transcript 预填。摘要在撒谎，transcript 不会。
   [代码 →](https://github.com/fly8848/paseo-handoff)

2. **人站在管线末端的信号采集**
   11 个 feed 进来，模型在中间过滤，一条摘要落到团队已经在用的聊天工具里。按计划跑，失败时大声报，没有需要盯的 dashboard。
   [代码 →](https://github.com/fly8848/sources)

## 最近在做什么

- `paseo-handoff`：把会话交接做成一级动作，而不是复制粘贴。
- 把能泛化的部分写下来：验证优先于评审，协议优先于 prompt。

## 我怎么工作

- 先交付最小的完整版本，再删掉不配占位置的那一半。
- README 里的每个声明，都应该能通过跑仓里的东西来验证。
- 需要人盯着的工具，不算做完。

---

想聊就在任意仓开 issue。
