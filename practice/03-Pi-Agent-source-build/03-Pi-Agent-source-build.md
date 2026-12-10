# 实践课3：Pi Agent 源码安装与编译

本次在小组仓库 `SoftwareGrp28/pi-hunnu-2026` 的本地副本 `D:\pi\pi-hunnu-2026` 上完成：确认环境 → 确认源码版本 → 读配置 → 装依赖 → 编译并验证产物 → 用本地源码跑一次会话。

## 一、实验环境

| 工具 | 实际版本 |
| --- | --- |
| Node.js | v24.14.1 |
| npm | 11.11.0 |
| Git for Windows | 2.56.1.windows.1 |
| 仓库目录 | `D:\pi\pi-hunnu-2026` |

![环境版本](image/s1-env.png)

*图1 `node --version`、`npm --version`、`git --version`。*

## 二、源码获取与版本确认

仓库是第二次实践课从教师组织 fork 到小组组织的版本，`origin` 指向小组仓库，当前分支 `main`，提交编号 `c3cc91632d0a1950fb122605b190233f2aa0006e`。

```text
origin  https://github.com/SoftwareGrp28/pi-hunnu-2026.git (fetch/push)
main
c3cc91632d0a1950fb122605b190233f2aa0006e
```

![仓库信息](image/s2-repo.png)

*图2 `git remote -v`、`git branch --show-current`、`git rev-parse HEAD`。*

## 三、阅读配置，确认安装与编译的依据

| 文件 | 观察结果 |
| --- | --- |
| `README.md` | `Development` 给出安装、构建、离线构建、检查、测试、源码运行六条命令 |
| `package.json` | `engines.node`、`workspaces`、`scripts`、`devDependencies` |
| `package-lock.json` | 锁定全部依赖版本与依赖关系 |
| `packages/` | 12 个子包（agent、ai、chord、codemode、coding-agent、durable、env、evals、mcp、schema、telemetry、tui），另有 `apps/` |
| `packages/coding-agent/package.json` | `bin.pi = dist/bundle/cli.js`；`build` 先 `tsc` 再打包进 `dist/bundle` |

**Node.js 版本要求在哪里？** 在根 `package.json` 的 `engines.node`，值为 `>=22.19.0`（第 69–71 行）；CLI 包 `packages/coding-agent/package.json` 也声明了同样的值，是依据而不是推测。

**`npm run build` 实际从哪里读取命令？** 读根 `package.json` 的 `scripts.build`。它是一串 `cd packages/xxx && npm run build` 用 `&&` 串起来的，即依次进入 11 个子包（`evals` 只用于评测，不在链路里），执行各子包自己的 `scripts.build`；`&&` 表示前一步成功才继续。npm 本身不做编译，真正动作由子包配置决定：多数是 `tsc -p tsconfig.build.json`，`ai` 包先跑模型目录生成脚本，`coding-agent` 包最后用 esbuild 打成单文件。

![engines.node](image/s3-engines.png)

*图3 根 `package.json` 的 `engines.node`。*

![scripts.build](image/s4-build-script.png)

*图4 根 `package.json` 的 `scripts.build` 与 `scripts.build:offline`。*

## 四、安装项目依赖

```powershell
npm install --ignore-scripts
```

该命令做的事：按 `package.json` 与 `package-lock.json` 解析并下载依赖，锁文件与声明一致时使用锁定版本；生成根 `node_modules` 并把工作区内的本地包链接进去；装好编译器、打包器等开发工具；`--ignore-scripts` 跳过 `postinstall`、`prepare` 等生命周期脚本，但不影响后面手动执行 `npm run build`。命令里没有 `-g`，所以只装当前项目依赖，不会把改过的 Pi 装成全局命令。

![安装依赖](image/s5-install.png)

*图5 安装结束输出：`added 335 packages, and audited 358 packages in 28s`，`6 vulnerabilities (5 high, 1 critical)`。*

输出里的三类信息要区分：`deprecated` 是依赖已停止维护的提示，`vulnerabilities` 是本次依赖树的审计结果（不是构建失败），两者都不影响安装成功。不执行 `npm audit fix --force`，它会改动课程使用的依赖版本。

## 五、本地编译与构建产物验证

### 1. 首次构建遇到的问题与解决

先按要求执行 `npm run build`，前面的包正常编译，到 `packages/ai` 的 `generate-models` 步骤中断：

```text
> node catalog/generate.ts --strict
Fetching NVIDIA NIM models...
Failed to fetch NVIDIA NIM models: [TypeError: fetch failed]
  cause: ConnectTimeoutError (integrate.api.nvidia.com:443, timeout: 10000ms)
npm error Lifecycle script `generate-models` failed with error: code 1
```

**原因**：这一步负责联网拉取模型目录数据（`models.dev` 全量目录 + NVIDIA NIM 的实时模型列表），`--strict` 下任何一个数据源失败就整条链中断。这是网络可达性问题，与源码、Node.js 版本无关。

**解决**：该步骤只是“刷新”模型数据，而所需数据已随仓库提交在 `packages/ai/src/providers/data/`（44 个 JSON、约 1.1 MB）。改用课程文档里给出的离线构建命令：

```powershell
npm run build:offline
```

它把 `ai` 包的 `build` 换成 `build:offline`（先 `check:model-data` 校验现有数据 → 直接 `tsc`），完全不联网；其余 10 个包的构建内容与 `build` 完全一致。

### 2. 构建结果与产物验证

```powershell
Test-Path .\packages\coding-agent\dist\bundle\cli.js
node .\packages\coding-agent\dist\bundle\cli.js --version
```

结果：构建退出码 `0`，`Built packages\coding-agent\dist\bundle (84 files, 9.4 MiB)`；`Test-Path` 输出 `True`；`--version` 输出 `1.5.2`，与源码包版本一致。

![构建与产物验证](image/s6-build.png)

*图6 构建最后一段输出、`Test-Path` 为 `True`、`cli.js --version` 为 `1.5.2`。*

`dist` 是构建产物目录，改代码要改 `src` 再重新构建；直接改 `dist` 会在下次构建时被覆盖。以后数据仍有效时继续用 `npm run build:offline` 即可。

## 六、启动本地源码版本并完成一次会话

```powershell
.\pi-test.bat --version
1.5.2
```

该脚本名字里有 `test`，但作用是用 Node.js 加载源码解析器直接运行 `packages/coding-agent/src/cli.ts`，不是跑测试套件。随后启动交互界面，发一句话提问：

```text
请用一句话说明源码和编译产物的区别。只回答问题，不修改文件。
```

第一次请求遇到 `api.deepseek.com:443` 连接超时（`UND_ERR_CONNECT_TIMEOUT`），重试后收到正常回复：源码是开发者编写、可读可改的原始文本（如 `.ts`），编译产物是经编译或打包工具生成的、由机器或运行时执行的 `.js`，可读性差、不供人直接编辑。说明本地程序启动成功，第一次失败只是模型接口网络问题，不是编译失败。

![源码入口版本](image/s7-pitest-version.png)

*图7 `.\pi-test.bat --version` 输出 `1.5.2`。*

![本地源码启动界面](image/s8-pi-ui.png)

*图8 在 `D:\pi\pi-hunnu-2026` 目录启动 Pi 交互界面。*

![会话](image/s9-session.png)

*图9 自己的提示词、先出现的超时错误与重试后的实际模型回复。*

**如何确保运行的是本地源码？** 用 `.\pi-test.bat` 从仓库根目录启动，它经 `.ps1` 由 Node 加载 `src/cli.ts`，不经过全局安装的 `pi`；同时用 `.\pi-test.bat --version` 与 `node .\packages\coding-agent\dist\bundle\cli.js --version` 两处对照，都得到与源码包一致的 `1.5.2`。

**两个入口各适合什么场景？** 源码入口 `pi-test.bat` 适合开发调试——改完 `src` 立刻验证，不用先打包；`dist/bundle/cli.js` 是 npm 包实际发布的入口，适合验证打包结果，确认用户拿到的产物与自己开发时行为一致。

## 七、小结

1. 源码在本地 `D:\pi\pi-hunnu-2026`，对应小组 fork 仓库的 `main` 分支提交 `c3cc916`。
2. 依赖装在仓库根 `node_modules`（npm workspaces 统一管理），不在各子包单独安装。
3. 构建由根 `scripts.build` 串起 11 个子包，本次因模型目录无法联网，用 `build:offline` 完成，退出码 0。
4. 当前运行的版本是 `1.5.2`，入口为 `dist/bundle/cli.js`，源码入口为 `pi-test.bat`。
