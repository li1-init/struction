# 嘉立创EDA Pro × Codex AI 使用说明书

> 架构 V3 / 客户端 4.1.100　　生成日期：2026-11-14
> 适用对象：用 Codex（本 AI）驱动「嘉立创EDA专业版」画原理图 / PCB 的场景。
> 每次开新会话时，把本文件或第 7 节的「开场模板」发给 AI 即可。

---

## 0. 一句话结论（先看这个）

你这台电脑的嘉立创EDA专业版 **已经具备「AI 直接控制」的能力**，不需要再装任何东西。

- 客户端内置了官方 **命令行客户端 CLI + 本地桥接 Bridge + MCP 服务器**；
- 我（Codex）通过 `lceda-pro invoke` 就能在打开着的编辑器里执行脚本、读取/绘制原理图和 PCB；
- 这一点已在 2026-11-14 实测通过（见第 2 节）。

所以你真正需要「操作」的只有一件事：**保持嘉立创EDA专业版客户端打开、并打开你要编辑的工程。** 剩下的交给我。

---

## 1. 你的环境现状（2026-11-14 实测）

| 项目 | 实测结果 |
|---|---|
| 客户端路径 | `C:\Program Files\lceda-pro\lceda-pro.exe` |
| 客户端版本 | `4.1.100.53085c8e`（文件 version 显示 v41.2.1-jlc-sa-win-x64.6） |
| 是否在 PATH | 是（`where lceda-pro` 可找到） |
| 桥接体检 `doctor` | `{"connected":true,"versionMatch":true,"resultChannel":true}` |
| 当前会话 `session list` | 有 1 个 `alive` 会话：`嘉立创EDA(专业版) - V4.1.100` |
| 实际执行测试 `invoke` | 成功在编辑器内执行 JS，读到 `eda` 全部命名空间（dmt_/sch_/pcb_ 等） |

结论：**通道正常，我确实能控制你的 EDA。**

---

## 2. 你装的三个扩展 与 官方 CLI 的定位（别混淆）

| 名称 | 是什么 | 对「AI 画图」的作用 |
|---|---|---|
| **原理图助手** | 给人用的智能插件：选器件自动查数据手册、定位典型应用电路、翻译、库存放置、BOM 对比 | 辅助**人**查阅资料；不是 AI 的接入通道 |
| **FreeRouting** | 一键把 PCB 推给开源 Freerouting 做自动布线 | 给**人**用的自动布线按钮；官方 API 也能自动布线（见第 5 节） |
| **Run API Gateway** | 第三方 WebSocket 桥接扩展，配合 `easyeda-api` Skill 给外部 AI 用 | 是**另一条**「让 AI 接入」的路线，需要装 Skill、启动 Bridge Server |
| **官方 CLI（内置）** | lceda-pro 自带的 `--mcp` / `invoke` / `doc` 本地桥接 | ✅ **真正让我接入的通道，你已具备，无需额外配置** |

> 关键点：文档里那个 `Run API Gateway` 只是其中一种「让 AI 接入」的方式。由于你的专业版客户端**内置了官方 CLI + 桥接**，我直接用它就行，**不需要**再去装 easyeda-api skill 或启动额外 Bridge Server。

---

## 3. 我要接入，你需要操作什么（重点）

### 3.1 其实已全部满足 ✅
1. 是**专业版桌面客户端**且 ≥ v4.1.70 —— 你是 4.1.100 ✓（网页版 / 在线版不支持桥接）
2. `lceda-pro.exe` 在 PATH 或能用完整路径 ✓
3. 编辑器窗口处于**打开**状态（一个窗口 = 一个 session）—— 现在有 1 个 alive ✓
4. 要编辑的工程是**你自己的、有编辑权限**（只读 / 他人共享工程无法放置与修改）

### 3.2 每次开新会话时，你只需：
- 打开嘉立创EDA专业版客户端，打开目标工程；
- 对我说一句「用 lceda 帮我……」（或粘贴第 7 节开场模板）。

我会自动先跑 `lceda-pro doctor` 和 `session list` 确认连接，然后再动手。

### 3.3 可选（增强，不做也能用）
- 想让「每个新会话自动知道这份说明书和接入方式」：已在 `C:\Users\Administrator\.codex\AGENTS.md` 放了一个**指向本文件的指针**（只在涉及 EDA 任务时生效，平时不干扰其它会话）。
- 想把 EDA 变成 Codex 的**原生 MCP 工具**（在工具列表里直接出现）：需要手动改 Codex 的 `config.toml` 增加一段 `lceda-pro --mcp` 配置。暂时**没有**改动现有配置以免影响其它设置；需要时告诉我，我帮你加。

---

## 4. 我用来控制 EDA 的命令速查（真实可用）

```powershell
# 1) 体检连接
& "C:\Program Files\lceda-pro\lceda-pro.exe" doctor | Out-String

# 2) 列出会话（拿到 sessionId，一个窗口一个）
& "C:\Program Files\lceda-pro\lceda-pro.exe" session list | Out-String

# 3) 打开某个工程（返回会话；.eprj3 文件夹工程与磁盘双向同步）
& "C:\Program Files\lceda-pro\lceda-pro.exe" open --path "C:/路径/工程.eprj3" | Out-String

# 4) 在编辑器里执行 JS（真正干活的地方）
& "C:\Program Files\lceda-pro\lceda-pro.exe" invoke --session <sessionId> --code "return await eda.dmt_Schematic.getCurrentSchematicInfo()" | Out-String

#    代码较大时写入文件再执行，避免命令行长度限制
& "C:\Program Files\lceda-pro\lceda-pro.exe" invoke --session <sessionId> --code-file "C:/路径/script.js" | Out-String

# 5) 查 API 签名/字段（写代码前必查）
& "C:\Program Files\lceda-pro\lceda-pro.exe" doc api --class-name SCH_PrimitiveComponent | Out-String
& "C:\Program Files\lceda-pro\lceda-pro.exe" doc api --class-name SCH_PrimitiveComponent --method-name create | Out-String
```

> ⚠️ PowerShell 注意：本程序的标准输出**不能被变量捕获**（`$x = & lceda-pro ...` 得到空）。必须用管道 `| Out-String` 或 `Start-Process -Wait -RedirectStandardOutput`。
> ⚠️ `invoke` 返回 `ok:true` 只代表「代码跑了」，不代表「业务成功」，要在脚本里自己判断结果并抛错。

---

## 5. 我能帮你画什么（能力清单，均已由 API 文档确认）

**原理图（Schematic）**
- 读取当前图页/工程结构与器件清单
- 放置器件/符号（`sch_PrimitiveComponent.create`、`placeComponentWithMouse`）
- 连线（`sch_PrimitiveWire`）、网络标签、创建/删除原理图与图页（`dmt_Schematic.*`）
- 导出网表 / BOM（`sch_Netlist`、`sch_ManufactureData`）、原理图 DRC（`sch_Drc`）

**PCB**
- 放置/修改器件、焊盘、导线、过孔、铺铜、丝印等（`pcb_Primitive*`）
- 图层/叠层管理（`pcb_Layer`）
- DRC（`pcb_Drc`）、DFM 可制造性（`pcb_Dfm`）
- **自动布线 / 自动布局**：`pcb_Document.autoRouting` / `autoLayout`（等价于 FreeRouting 的能力，可直接由我驱动）
- 生产资料：Gerber / 钻孔 / 坐标文件（`pcb_ManufactureData`）

**工程**
- 新建 / 打开 `.eprj3` 工程、文档树管理（`dmt_Project` / `dmt_Board` 等）

> 具体方法签名每次都会先用 `doc api` 现查（客户端版本会变，以帮助输出为准）。

---

## 6. 典型工作流（你可以这样对我说）

- 「用 lceda 读一下我现在打开的原理图，把器件和网络列出来。」
- 「用 lceda 帮我画一个 NE555 最小系统（原理图），元件按常规布局。」
- 「把当前原理图导出 BOM 到我指定目录。」
- 「对当前 PCB 做一次 DRC，把违规项列给我。」
- 「对当前 PCB 自动布线，完成后自动 DRC。」
- 「检查这个原理图有没有漏接的引脚，生成检查报告。」

每一步都会：先 `doc api` 查签名 → 执行 → 检查 `ok` 与业务结果 → 验证文件落盘。

---

## 7. 每次新会话的开场模板（复制这段发给 AI）

```
你现在可以控制嘉立创EDA专业版（lceda-pro 内置 CLI）。
请先运行 `lceda-pro doctor` 和 `lceda-pro session list` 确认连接，
接入细节参考桌面文件《嘉立创EDA接入Codex-AI使用说明书.md》。
确认无误后，帮我：<在这里写你的需求，例如：画一个 5V 转 3.3V LDO 电路>。
```

---

## 8. 常见问题排查

| 现象 | 处理 |
|---|---|
| `doctor` 显示 connected:false | 先打开嘉立创EDA专业版客户端；或运行 `lceda-pro activate` 唤醒服务窗口 |
| 提示找不到 `lceda-pro` | 用完整路径 `C:\Program Files\lceda-pro\lceda-pro.exe`，或把该目录加入系统 PATH |
| `session list` 里没有 alive 会话 | 打开一个工程窗口；或用 `lceda-pro open --path` 打开 |
| 提示权限/只读 | 换成自己有编辑权限的工程；他人共享的只读工程无法写入 |
| PowerShell 拿不到命令输出 | 用 `| Out-String`，不要用变量直接接收 |
| `invoke` 返回 ok 但没效果 | 看返回里的业务字段/错误；`ok` 只代表代码执行了 |

---

## 9. 参考文档

- 内置离线文档：`C:\Program Files\lceda-pro\docs\`
  - `cli-for-ai.md`（给 AI 的命令行说明）
  - `easyeda-cli.md`（CLI / 桥接 / MCP 概念）
  - `easyeda-format.md`（`.eprj3` 设计文件格式）
- 在线 API 参考：https://prodocs.lceda.cn/api/reference/pro-api.html
- 在线 CLI 文档：https://prodocs.lceda.cn/api/guide/cli.html

---

_本文件由 Codex 生成，可随时更新。若客户端升级导致命令变化，以 `lceda-pro --help` 的实时输出为准。_
