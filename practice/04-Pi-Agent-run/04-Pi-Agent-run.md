# 实践课4：Pi Agent 的模型调用与运行流程

## 一、源码修改

两行日志都加在 `packages/agent/src/agent-loop.ts`，按语句定位（小组版本行号与教师演示版略有偏移）。

| 日志 | 位置 | 代码 |
| --- | --- | --- |
| ① 请求模型前 | `streamAssistantResponse` 内，第 413 行，紧贴 `await streamFunction(...)` 上方 | `console.error("[P4] Agent 即将请求模型");` |
| ② 工具结果入上下文后 | `runLoop` 内 `for (const result of toolResults)` 循环里，第 285 行，紧跟 `currentContext.messages.push(result)` | `console.error("[P4] 工具结果已加入上下文");` |

![第一处日志](image/s1-log-before-model.png)

*图1 第 413 行新增日志，下方即为 `const response = await streamFunction(config.model, llmContext, {...})`。*

![第二处日志](image/s2-log-after-toolresult.png)

*图2 第 285 行新增日志，位于 `for` 循环内、`push(result)` 之后。*

## 二、重新编译与启动

![构建](image/s3-build.png)

*图3 构建结束输出。*

![退出码](image/s4-exit-code.png)

*图4 `$LASTEXITCODE` 为 `0`。*

![启动](image/s5-start.png)

*图5 用 `node .\packages\coding-agent\dist\cli.js` 打开的本地编译版界面，版本 v1.5.2。*

## 三、两次会话对比

项目根目录的 `practice4.txt` 写入代号 `P4-28-HNNU`，两个会话都使用同一模型、各自新开。

| 会话 | 输入指令 | 是否调用工具 | 实际 `[P4]` 日志（按顺序） | 模型调用轮数 | 最终回复 |
| --- | --- | --- | --- | --- | --- |
| A 直接问答 | 请直接用一句话解释什么是 Git 分支。 | 否 | ① | 1 | Git 分支是从某个提交分出的独立开发线，让不同工作互不干扰并可按需合并。 |
| B 读取文件 | 请用 `read` 工具读取当前目录的 `practice4.txt`，并告诉我文件中的实验代号。 | 是，1 次 `read` | ① → ② → ① | 2 | 文件中的实验代号是 `P4-28-HNNU`。 |

会话 A 的日志：

```text
[P4] Agent 即将请求模型
```

会话 B 的日志：

```text
[P4] Agent 即将请求模型
[P4] 工具结果已加入上下文
[P4] Agent 即将请求模型
```

![会话 A](image/s6-session-a.png)

*图6 会话 A：指令、超时提示、最终回复，底部为 1 条“即将请求模型”。*

![会话 B](image/s7-session-b.png)

*图7 会话 B：指令、`read D:/pi/pi-hunnu-2026/practice4.txt` 记录、代号回复，底部为“工具结果已加入上下文”和“即将请求模型”。*

**谁实际读了文件？** 是 `read` 工具。agent 层从模型返回的 `tool_calls` 里取出调用参数，交给工具执行器真正打开文件；模型本身没有读文件的能力，它只是发出了一次工具调用请求。

**下一轮模型请求多带了什么？** 多带了一条工具结果消息，内容是 `practice4.txt` 的正文。所以第二次“即将请求模型”时，上下文里已经有了文件内容，模型才能答出 `P4-28-HNNU`。

**两轮对比。** 会话 A 只发一次模型请求，没有工具，1 轮就结束；会话 B 是 2 轮：第 1 轮模型要求读文件，工具执行后写入结果（②），第 2 轮带着这条结果再请求模型（①），模型据此作答。

## 四、运行流程简图

![运行流程图](assets/runtime-flow.png)

*图8 coding-agent → agent → ai → 远程模型服务，以及工具 read 的介入位置；①② 为本次新增的两处日志。*
