---
name: stata-mcp-csmar
description: 在 Windows 上通过 Stata Desktop MCP 执行 Stata 命令或 .do 文件、复用已打开的 Stata 窗口、诊断 COM 和插件问题。涉及查找、查询或下载实证研究所需的 CSMAR 数据时，用 CSMAR-PYTHON API 取数，再交给 Stata 分析。
---

# Stata MCP 与 CSMAR 取数

先根据用户的目标选择流程。已有本地数据就直接用 Stata。要求获取新的 CSMAR 经济金融数据（例如上市公司财务、股价、治理和供应链指标）时，优先走流程 3。用户指定其他来源时，按其指定来源处理。需要取数并回归时，先交付可核对的数据，再运行分析。

## 安装与依赖

本技能依赖 [YUYU-gdx/stata-desktop-mcp](https://github.com/YUYU-gdx/stata-desktop-mcp)，它由原 `YUYU-gdx/stata-fix` 改名发布。安装前准备好已安装并授权的 Stata、Git 和 `uv`，并确保 Codex 能在 PATH 上找到 `uvx`。

- Codex Desktop：执行 `codex plugin marketplace add YUYU-gdx/stata-desktop-mcp`，在桌面端插件列表里选择 **Stata Desktop MCP** 并安装。插件同时加载本技能和 MCP，首次启动时 `uvx` 下载发布版及 Python 依赖。
- 只接入 MCP：执行 `codex mcp add stata_desktop -- uvx --from git+https://github.com/YUYU-gdx/stata-desktop-mcp.git@v0.2.0 stata-desktop-mcp`。采用其中一种安装方式，同一会话只需一个实例。MCP-only 安装需要单独把本技能放到客户端技能目录。

## 1. 通过 MCP 跑 Stata

1. 找到当前会话中 `stata_desktop` 的 `stata_detect` 和 `stata_run`。旧版 stata-fix 与新版可能同时出现在工具列表。只选择由本仓库插件提供的 `stata_desktop` 实例，核对启动包名和路径。对候选实例调用 `stata_detect`，选 `found=true` 且路径正确的实例。后续检测、执行、窗口连接都使用同一实例。
2. Windows 默认用 `backend=com`。MCP 通过 Stata Automation 创建或复用专用实例。日常分析直接用 `stata_run`，已有 `.do` 用 `do "D:/path/to/job.do"`。Stata 脚本内优先用绝对路径，涉及相对路径时明确项目工作目录。
3. 先验证 `display 2+2` 返回 `4`。需要验证回归时可在专用测试会话运行 `sysuse auto, clear` 后接 `regress price mpg`。实测基准为 74 条观测、`mpg` 系数约 −238.89435、R² 约 0.21958286。复用用户的交互窗口时先检查当前数据，取得覆盖授权后才用 `clear` 或替换内存数据。
4. 同时检查 `rc`、`output` 和 `error`。失败时给出 Stata 返回码和最相关的日志行。报告结果以实际输出为准，需要核对时在同一次执行中读取 `e()` 或 `r()`。临时包装脚本和日志默认在工作区的 `.stata-fix`，实际位置以 `runtime_dir` 为准。

## 2. 把 Stata 窗口留给用户

- Stata Automation 专用实例随 COM 客户端持有的对象及其进程生命周期变化。一次性 MCP 测试结束后，窗口可能只闪一下。用户要求窗口保持打开时，复用用户指定的窗口，或正常启动一个独立桌面实例。PowerShell 用 `Start-Process -FilePath <已确认的Stata.exe> -WindowStyle Normal -PassThru` 并记录 PID。保留该进程，用户需要时可以手动切回。只有明确要求始终置顶时才改变窗口置顶状态。
- 用户希望 Codex 接管该窗口时，调用同一 MCP 实例的 `stata_gui_windows`，按 PID 找到刚启动的窗口，或按用户给定的标题确认目标。目标无法唯一确定时才请用户选择。用 `stata_attach_gui_window(hwnd)` 连接，先试 `display 2+2` 或 `describe`。如果用户明确指向已有 Automation 会话，可用 `stata_attach_existing`。
- `attached=true` 仅表示已选中目标。曾实测 `stata_run` 随后报 `SetForegroundWindow`，即使 PowerShell 的 `AppActivate(PID)` 返回成功。窗口保持打开和 MCP 能驱动窗口需要分别确认。可请用户切到目标 Stata 窗口后重试一次。若仍受 Windows 焦点限制，保留窗口，并使用专用 COM 实例或 CLI 完成分析。切回默认 COM 时使用未连接手动窗口的实例或重新加载 MCP。GUI 路线通过新生成的日志回传输出，历史 Results 内容以已有日志为准。

## 3. 用 CSMAR API 取数，再交给 Stata

1. 调用现有 `csmar-python` 技能，按其实际 API 约定执行。可从技能目录加载，也可读取 Windows 用户目录下的 `.agents/skills/csmar-python/SKILL.md`。使用已安装 CSMAR SDK 的 Windows Python，入口是 `from csmarapi.CsmarService import CsmarService`，随后实例化 `CsmarService()` 并调用 `login(account, pwd)`。优先使用用户已配置的个人账户凭据来源。避免把密码写进命令行、脚本、日志、版本库或回复。凭据或购买权限缺失时说明具体缺项。
2. 根据研究口径确认样本范围、期间、频率和变量。用 `getListDbs()` → `getListTables(databaseName)` → `getListFields(tableName)` 查账户可访问的表和字段，必要时用 `preview(tableName)` 核对实际值、日期及编码。检查指标口径、合并或母公司报表类型、计量单位和键。先验证再选字段，避免靠变量名猜测。
3. 用 `queryCount(columns, condition, tableName, startTime, endTime)` 确定规模，小批量用 `query_df`。条件中省略 `order by`。单批最多 200,000 条，超量用 `limit offset,count` 或 `getPackResultExt` 下载，再按 SDK 返回的路径用 `unzipSingle`、`loadData`。同一条件和日期范围受 30 分钟重复查询限制，优先复用已取回的数据，避免反复发送同一数据查询。分页结束后核对总行数、缺页和跨页重复。
4. 将原始下载留在约定的数据目录，另存清洗结果。证券代码按字符串保留前导零。先检查公司、期间及必要的报表类型等字段是否构成唯一键，处理缺失与重复后再合并。优先把检查后的数据导成 `.dta`；用 CSV 时，在 Stata `import delimited` 中把证券代码对应列显式指定为字符串，并检查日期、中文列和值。按项目数据目录约定保存，避免提交采购数据或运行产物到 Git。
5. 用流程 1 读入数据，并先用 `describe`、`count`、`isid` 等检查导入。报告实际使用的 CSMAR 表、字段、过滤条件、日期和行数。保持数据下载状态与模型估计状态可分别核验。

## 4. 安装、故障与 CLI 备用路径

- **检测找不到 Stata**：`found=false` 表示本次自动发现失败。先看进程路径、Windows 安装记录和实际文件。本机验证路径为 `D:/0_XTJU/stata/StataMP-64.exe`，其他机器按实际情况确认。将 `STATA_PATH` 写入正确 MCP 启动项的 `env`，重新加载进程，再次检测。项目 shell 命令遵循 `AGENTS.md` 的 `rtk` 约定。
- **先把症状定位到一层**：用 `codex mcp list` 或插件的 MCP 面板确认配置来源，避免直接修改插件缓存。用下方发布命令启动同一版本，通过 MCP 客户端完成 `initialize` → `tools/list` → `stata_detect` → `stata_run("display 2+2")`。启动失败先查 stderr，检测失败先查路径，执行失败再查 COM、日志或窗口。用临时 `.do` 和官方 `/e do` 单独验证 Stata 本体。回报时附完整错误码、后端、脚本的最小复现，以及实际输出。提交 issue 前去掉账户、许可证、数据和绝对私有路径。
- **MCP 启动时报 `No module named 'mcp.server.fastmcp'`**：这是旧版无依赖上界时解析到 MCP SDK 2.x 的典型错误。发布版在包声明中锁定 `mcp>=1.27.1,<2`。更新到本仓库发布版，再启动新会话。维护旧版时临时用 `uvx --with "mcp<2"` 复现或验证依赖冲突。
- **自定义安装目录**：配置样例使用占位路径，先确认实际可执行文件。已安装插件时优先将 `STATA_PATH` 配置到 Codex 启动环境后重启。手动注册 MCP 时可以直接加 `--env STATA_PATH=D:/path/to/StataMP-64.exe`。

```powershell
codex mcp add stata_desktop --env STATA_PATH=D:/path/to/StataMP-64.exe -- uvx --from git+https://github.com/YUYU-gdx/stata-desktop-mcp.git@v0.2.0 stata-desktop-mcp
```

- **COM 报 `0x80040154` / `-2147221164`**：Stata Automation 类未注册。确认 Stata 可执行文件路径正确，且没有正在用的 Stata 会话。在具备权限且需要修复时，用该可执行文件执行 `/Register`，随后实测 `stata_run`。仅检测到 `backend=com` 或看到进程启动都不足以证明 COM 已成功。COM 不可用时可检查插件是否落到 PyStata，或使用 CLI。
- **CLI 备用**：在可写的任务目录用 Windows 的 `StataMP-64.exe /e do "job.do"`。PowerShell 用 `Start-Process -Wait -PassThru`，明确设置 `-WorkingDirectory`，保证含空格的脚本路径在参数中有引号。运行结束后同时检查进程退出码、工作目录下本次生成的 `job.log` 和预期输出文件，留意日志中的 Stata `r(...)` 错误。`/e` 是批处理，任务结束会退出。要留下交互窗口，走流程 2。

参考：[Stata Desktop MCP](https://github.com/YUYU-gdx/stata-desktop-mcp) · [提交问题](https://github.com/YUYU-gdx/stata-desktop-mcp/issues) · [Stata Automation](https://www.stata.com/automation/) · [官方 Windows 批处理](https://www.stata.com/support/faqs/windows/batch-mode/)
