# 实践课5：Pi Agent 源码泛读与功能定位

## A. 单轮交互与工具调用

`handoff.txt` 写两行：`待办：补充 README 的启动说明` / `启动命令：npm run demo -- --profile ember-462`。在新会话提问“请用 read 工具读取当前目录的 handoff.txt，原样告诉我待办和启动命令”，一次 `read` 就把两行原样返回，日志为 ① ② ①。

![图1 单轮工具调用的代码级时序](assets/fig1-sequence.png)

*图1 五条生命线：用户 → 交互与会话层 → Agent 执行层 → 模型请求层 → read 工具。*

代码上的对应关系：

| 环节 | 实际代码 |
| --- | --- |
| 输入入口 | `interactive-mode.ts:3325` `defaultEditor.onSubmit`，非斜杠命令走到 `:3494` `this.session.prompt(text)` |
| 启动循环 | `agent-session.ts:1982` `agent.prompt(messages)` → `agent.ts:382` `Agent.prompt()` → `agent-loop.ts` `runLoop` |
| 模型边界 | `agent-loop.ts:414` `streamFunction(config.model, llmContext, …)`（日志 ① 在 `:413`）；内部由 ai 包适配器对 `api.deepseek.com` 发起 HTTPS 请求并解析流式响应 |
| 工具执行 | `coding-agent/src/core/tools/read.ts:301-308`：`ops.createReadStream && isStreamableRange(...)` 时走 `selectLinesFromStream(fs.createReadStream)`，即**流式读取**；只有图片或不可流式范围才 `readFile` 整文件读 |
| 结果回填 | `agent-loop.ts:284-286` `currentContext.messages.push(result)`，日志 ② 紧跟其后 |
| 显示回复 | `interactive-mode.ts:3649` `message_update`（流式刷新）、`:3685` `message_end`（定稿）→ `streamingComponent.updateContent` |

## B. 恢复会话与新建会话

同一目录、同一模型、同一句话（“接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。”）的实测结果：

| 方式 | 是否调用工具 | 回答 | 模型调用日志 |
| --- | --- | --- | --- |
| `node .\packages\coding-agent\dist\cli.js -c` 恢复 A 会话 | 否 | 直接写出 `npm run demo -- --profile ember-462`，并起草了 README 启动说明，同时说明缺少命令用途等上下文 | 1 条 ① |
| `/new` 新建会话 | 否 | “本次会话中没有任何交接单的内容……请提供交接单中的启动命令” | 1 条 ① |

![图2 恢复旧会话与新建会话的消息构成](assets/fig2-session.png)

*图2 两条分支：左边从会话文件恢复历史后再提问，右边历史为空。*

两种情况的差别只在**发给模型的消息**：`-c` 打开 A 阶段保存的会话文件（`~/.pi/agent/sessions/…/<id>.jsonl`），把 user / assistant / tool 消息重新装回上下文，所以新提问之前已有 A 轮 `read` 的工具结果；`/new` 建的是空会话，上下文里只有系统提示和这一次提问，模型无从得知 `ember-462`。两次都没有调用工具，说明恢复出的命令来自历史，不是重新读文件。
