# Datapack 全功能测试计划

- **被测版本：** 仓库 `master` 当时 `HEAD`（`c1c14da`）及本 QA 文档所在分支
- **编写日期：** 2026-08-26
- **约束：** 不修改产品代码（Go / 前端 / 现有 `*_test.go` / Playwright 均不改）；`docs/examples` 一律先复制再操作
- **口径：** [README_zh.md](../../README_zh.md)「可以用 Datapack 做什么」、[docs/design.md](../design.md) §6 / §10、[Skyharbor 教程](../examples/skyharbor-content/README_zh.md)

本文件是执行前写好的测试计划。用例清单见 [test-cases.md](test-cases.md)，执行后的缺陷见 [bug-report.md](bug-report.md)。

## 目标

在不改产品逻辑的前提下：

1. 先按产品宣称的全部功能写可执行用例（编号、前置、步骤、期望）。
2. 再分层逐条执行：现有自动化 → Service 探索脚本 → 真实 Wails 窗口。
3. 只把可复现问题写入缺陷文档；设计里写明的后续版本能力不当作缺陷。

## 交付物

| 文件 | 作用 |
|---|---|
| [plan.md](plan.md) | 本计划（范围、顺序、判定标准） |
| [test-cases.md](test-cases.md) | 用例 TC-P/T/G/S/F/M/C/D/B/E/H/U/X/Q |
| [bug-report.md](bug-report.md) | 可复现缺陷、观察项、非缺陷边界 |
| `/opt/cursor/artifacts/qa/` | 命令日志、Service 结果 JSON、GUI 截图（不入库） |

探索脚本放在工作区临时目录 `.qa-runner/`，**不提交**。

## 测试范围

按产品功能面拆分，而不是按现有测试文件拆分。现有自动化只是执行手段之一。

| 模块 | 覆盖点 | 主要入口 |
|---|---|---|
| P 工程生命周期 | 新建、打开 `.dtproj`、另存为、打开损坏工程、欢迎页 | `CreateProject` / `OpenProject` / `SaveProjectAs`；GUI 文件菜单 |
| T 工程树与标签 | namespace 折叠、打开表/Schema、多标签、右键新建/重命名/删除 | `frontend/src/tree/Tree.tsx` |
| G 表格编辑 | 字符串/整数/数字/布尔/枚举/数组/结构体/可空；清空；公式栏；粘贴；列宽；显示名 | `frontend/src/table/TableGrid.tsx` |
| S Schema | 公共/本地、type/constraint、列 Schema、创建/重命名/删除保护 | `frontend/src/schema/SchemaEditor.tsx` |
| F 外键 | 标量/数组选择、校验、跳转、重命名同步、删除保护；**从 UI 新建外键** | `_tool.foreignKeys`；核实是否有设置 API |
| M 公式 | 同行、同表跨行、预览不写回 `rows`、非法引用、循环、外键列禁止公式 | `SetCellFormula` |
| C 评论 | 添加/编辑/清除、悬停 | `SetCellComment` |
| D 诊断与导航 | 编译/Schema/公式/外键定位；损坏文件占位 | 诊断面板 / `Navigate` |
| B 编译 | 自动/手动、待编译、导出前强制完整编译 | `SetCompileMode` / `Compile` |
| E 导出 | 项目表选择、表级列选择、CSV 金标准、错误挡住导出且不覆盖旧 CSV | `Export` / `SetProjectExportSettings` / `SetTableExportSettings` |
| H 历史 | Undo/Redo、跨表重命名作为一笔历史 | `Undo` / `Redo` |
| U 设置 | 中英、light/dark/system、日志面板 | `SetLanguage` / `SetTheme` |
| X 持久化 | 自动保存、行按主键稳定排序、空工程闭环 | 源文件与 `CreateProject` |
| Q 自动化基线 | `go test`、race、typecheck、Playwright | 只跑不改 |

**明确不测（产品边界，不记缺陷）：** 通用 CUE 编辑、跨表公式、任意嵌套、非 CSV 导出、安装器/文件关联、Git 冲突结构化合并、外部文件监视。

**执行前已知需核实的缺口（与宣称冲突才记缺陷）：**

- `test/README.md` 写明 Service 无法设置 `_tool.foreignKeys`；列 Schema 表单也没有「引用目标表」。README 宣称「使用外键连接表」。
- `CreateSchemaFile` 生成的空包是否出现在工程树。
- `CreateTable` 默认未配置 `_export`；需核实 `SetTableExportSettings` / GUI 能否让新表导出。

## 执行顺序

```mermaid
flowchart TD
    writeCases[编写 test-cases.md]
    autoGo[执行 go test 与 race]
    autoE2E[执行 Playwright e2e]
    serviceExplore[按用例编号跑 Service 探索脚本]
    guiTest[构建并操作真实 Wails 窗口]
    bugs[汇总 bug-report.md]
    writeCases --> autoGo --> autoE2E --> serviceExplore --> guiTest --> bugs
```

1. **写用例**：TC-P01… 形式编号，优先覆盖 Skyharbor 教程第 1–11 步和「建议实验」。此阶段不跑测试。
2. **现有自动化（只跑不改）**
   - `go test ./...`
   - `go test -race ./...`
   - `npm --prefix frontend run typecheck`
   - `npm --prefix frontend run test:e2e`（后端为 mock，只证明 UI 接线）
3. **按用例补执行（不入库）**：对 `docs/examples` **副本**用 `workspace.Service` 一次性脚本验证自动化未覆盖的语义。
4. **真实 GUI**：`./scripts/build.sh` 启动桌面应用，用 Skyharbor 副本走教程路径。文件对话框测不到则记环境限制，不编造结果。
5. **写缺陷文档**：只收录可复现问题。版本边界单独列「非缺陷」。

## 缺陷判定标准

- **严重：** 数据损坏、错误数据可导出、非法 CUE 写盘、删除保护失效。
- **一般：** 宣称功能不可达、诊断无法定位或文案错误、Undo 丢失源文件语义、源契约被静默抹掉。
- **轻微：** 文案、主题、布局；前端已防护但 API 无同样约束。
- **非缺陷：** README「当前版本边界」与 design.md「可以后续再做」列出的限制。

## 不做的事

- 不修复任何发现的 bug。
- 不新增或修改仓库内自动化测试。
- 不把探索脚本提交进仓库。
