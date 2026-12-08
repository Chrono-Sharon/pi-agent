# 实践课2：小组组织建仓与 Pi Agent 源码阅读
---

## 一、源码获取

![图 S1 本地仓库信息](image/s1-terminal.png)

---

## 二、模块分析表

| 子文件夹 | 实现什么功能 | build 执行什么、生成什么 | 直接依赖 | 依据 |
| --- | --- | --- | --- | --- |
| `telemetry` | 厂商无关的遥测契约（context/span）、指标 schema、无操作与内存实现 | 默认 tsc → `dist/` | 无 | `package.json:31`、README |
| `schema` | 无 `eval` 的 JSON Schema 构建与校验，编译为闭包 | 默认 tsc → `dist/` | 无 | `package.json:29`、`src/index.ts` |
| `chord` | 跨进程对象与插件热重载：对象类型、facet、引用、文档、store | 默认 tsc → `dist/`，入口多（http、workers、web、react、tui…） | `schema`、`telemetry` | `package.json:151`、README |
| `tui` | 终端 UI 框架：差分渲染、同步输出、组件、内联图片 | 默认 tsc → `dist/`；原生模块另用 `build:native:*` | 无 | `package.json:9-12` |
| `codemode` | QuickJS-WASM 沙箱中运行模型写的 JS，只暴露注入工具 | 默认 tsc → `dist/` | 无 | `package.json:46`、README |
| `mcp` | 独立 MCP 客户端：stdio、Streamable HTTP、内存传输 | 默认 tsc → `dist/` | 无 | `package.json:34`、README |
| `ai` | 统一 LLM API：provider、鉴权、流式、工具调用、token/成本 | `generate-models` 生成 `src/models.generated.ts` → 校验 → tsc → 拷 `providers/data` 到 `dist/` | `schema`、`telemetry` | `package.json:76-77` |
| `durable` | 可持久化 agent harness：先落盘再展示，崩溃可续跑 | 默认 tsc → `dist/` | `chord`、`ai`、`codemode`、`schema`、`telemetry` | `package.json:133`、README |
| `env` | 远端执行环境：SSH 到远端 Rust daemon | 默认 tsc → `dist/`；daemon 由 `build:daemon`（cargo）单独构建 | `chord`、`durable` | `package.json:26-27` |
| `agent` | 有状态 agent 循环：工具执行 + 事件流 | 默认 tsc → `dist/`（5 个源文件） | `ai`、`schema` | `package.json:21`、README |
| `coding-agent` | 终端 coding agent CLI：工具、会话、扩展、多种运行模式 | tsc 出 `dist/` 并补可执行位、拷主题/图片/模板资源，再 esbuild 打包成 `dist/bundle/cli.js` | `agent`、`ai`、`codemode`、`mcp`、`tui` | `package.json:33-36`、`scripts/build-coding-agent-bundle.mjs` |

---

## 三、依赖关系图

箭头为**使用方 → 被依赖方**。可编辑图源：`assets/module-dependency.mmd`；矢量版：`assets/module-dependency.svg`。

![Pi 模块层级与直接依赖关系](assets/module-dependency.png)

```mermaid
flowchart TB
    subgraph L3["L3 顶层应用"]
        CA["coding-agent"]
        ENV["env"]
    end
    subgraph L2["L2"]
        AG["agent"]
        DU["durable"]
    end
    subgraph L1["L1"]
        AI["ai"]
        CH["chord"]
    end
    subgraph L0["L0 无内部依赖"]
        TE["telemetry"]
        SC["schema"]
        TUI["tui"]
        CM["codemode"]
        MCP["mcp"]
    end

    CA --> AG
    CA --> AI
    CA --> TUI
    CA --> CM
    CA --> MCP
    ENV --> DU
    ENV --> CH
    AG --> AI
    AG --> SC
    DU --> CH
    DU --> AI
    DU --> CM
    DU --> SC
    DU --> TE
    AI --> SC
    AI --> TE
    CH --> SC
    CH --> TE
```

---

## 四、三个问题

### 1. 根目录与子模块的 `npm run build` 分别读取什么配置、执行什么工作？

根目录不编译任何代码，读的是根 `package.json`（`workspaces` 与 `devDependencies`）和各包的 `package.json` 的 `scripts.build`、各包 `tsconfig.build.json`（继承根 `tsconfig.base.json`），按链依次调用，任一失败即中断；它不构建 `apps/*`，也不构建 `evals`。

子模块分两类：9 个包是纯 `tsc`，把 `src/**/*.ts` 编到 `dist/`；`ai` 额外先用 `catalog/generate.ts --strict` 重新生成模型目录源码再编译，`coding-agent` 额外补可执行位、拷非 TS 资源并用 esbuild 打成 bundle。

### 2. 构建顺序和模块依赖有什么关系？相邻构建的模块是否一定互相依赖？

顺序是依赖关系的**拓扑排序**。因为各包的 `main`/`types` 都指向 `./dist/...`，下游编译时解析的是上游产物；`env` 的 `tsconfig.build.json` 更直接把 `chord`、`pi-ai` 映射到 `../*/dist/index.d.ts`，把顺序写成了配置。

相邻的模块**不一定**互相依赖：`telemetry` 与 `schema` 相邻但互不依赖；`tui`、`codemode`、`mcp` 连续相邻却两两无关；`ai` 与 `chord` 同属 L1、顺序可互换。只有 `schema`/`telemetry` → `ai`/`chord` → `agent`/`durable` → `env`/`coding-agent` 这条骨架上的顺序是强制的。

### 3. 选一条至少涉及三个模块的依赖路径，说明这些模块如何分工

`coding-agent` → `agent` → `ai` → `schema`：

- `schema`：定义并校验结构化数据，把工具参数、配置等写成 schema 并编译成闭包；
- `ai`：用 schema 校验工具参数，负责一次模型请求的鉴权、流式收发与 token/成本统计；
- `agent`：维护对话状态，调用 `ai` 取流式响应，执行工具调用并把结果回填，驱动 agent 循环；
- `coding-agent`：接上真实工具（read/bash/edit/write）、会话与 TUI，打包成可执行的 `pi`。

即 `schema` 定数据结构、`ai` 定与模型怎么交互、`agent` 定循环怎么走、`coding-agent` 定用什么界面和工具。
