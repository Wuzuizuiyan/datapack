# Datapack 全功能测试缺陷报告

- **被测版本：** `c1c14da`（相对 `master`）+ 本 QA 文档分支
- **执行日期：** 2026-08-26
- **计划：** [plan.md](plan.md)
- **用例：** [test-cases.md](test-cases.md)
- **约束：** 本轮只记录、不修复产品代码

## 执行摘要

| 层 | 结果 |
|---|---|
| `go test ./...` | 通过 |
| `go test -race ./...` | 通过，无 data race |
| `frontend` typecheck | 通过 |
| Playwright e2e（mock 后端） | 42 / 42 通过，只证明 UI 接线 |
| Service 探索（Skyharbor 等副本） | 见 [test-cases.md](test-cases.md) 执行记录 |
| 真实 Wails GUI | 欢迎页、打开工程、网格、外键下拉、评论、主题、Schema 编辑器、编译模式、日志面板已走通 |

**用例统计：** [test-cases.md](test-cases.md) 114 条 → 通过 98 / 失败 9 / 待 GUI 7。Service 脚本把 TC-E02 拆成三个样例并加了 TC-G09b，探测共 117 条。

本轮 **没有发现「严重」级缺陷**（未观察到错误数据可导出、非法 CUE 写盘、删除保护失效或静默覆盖磁盘）。

确认缺陷 9 条：一般 7、轻微 2。另有观察项 2 条（未升为确认缺陷）。

---

## 确认缺陷

### BUG-01 可空字段清空写成空字符串而不是 null

- **用例：** TC-G05（连带 TC-G25 可空路径）
- **严重级别：** 一般
- **影响：** 可空字符串语义；教程要求可空 ≠ 空字符串
- **复现：**
  1. 打开 Skyharbor 副本，`content.effect`，行 `mend`，列 `description`（Schema 为 `string | null`）。
  2. 调用 `ClearCell`，或 GUI 清空该单元格。
- **期望：** 写入 `null`（或字段缺省），与空字符串区分。`docs/design.md`：空字符串是实际值；`null` 表示缺失。教程：「可空字段与空字符串不是同一个概念。」
- **实际：** 源文件变成 `description: ""`。`schemamodel.DefaultExpression` 对 `KindString` 一律返回 `""`，不看 `nullable`。
- **证据：** Service 结果 `TC-G05`。仓库内单元测试 `TestClearNullableCellWritesDefault` 把 `""` 写成期望，当前行为被测试固化。
- **位置：** `internal/schemamodel/model.go` `DefaultExpression`；`internal/workspace/workspace_test.go` `TestClearNullableCellWritesDefault`

### BUG-02 Service 粘贴不跳过外键列

- **用例：** TC-G24
- **严重级别：** 轻微
- **影响：** 外键列保护只在前端
- **复现：**
  1. 打开 `content.item`。
  2. 通过 `workspace.Paste` / `document.PasteCells` 向外键列 `effectID` 粘贴 `"snare"`。
- **期望：** 与前端一致：不向外键列写入粘贴值（前端 `TableGrid` 在选区含 `foreignKeyTable` 时直接 `return`）。
- **实际：** Service 写入成功，单元格变为 `effectID: "snare"`。
- **证据：** Service `TC-G24`。前端保护见 `frontend/src/table/TableGrid.tsx` 剪贴板处理；后端 `document.PasteCells` 无外键检查。
- **说明：** 真实 GUI 粘贴路径被前端挡住；缺陷是 API / 非 GUI 调用缺少同样约束。

### BUG-03 可空外键写入 null 后被当成非法值

- **用例：** TC-F06
- **严重级别：** 一般
- **影响：** nullable 外键无法表示「无引用」；会挡住导出
- **复现：**
  1. `content.character.startingItem` 类型为 `common.#GameID | null`。
  2. `UpdateCell` 写入 `null`。
- **期望：** `null` 表示缺失，无外键存在性诊断（`design.md` 外键节：`null` 表示缺失；无默认值时是否允许缺失由 `#Row` 决定）。
- **实际：** 诊断 `foreign key value must be a string or list of strings`。`foreignkey.referenceValues` 只接受字符串或字符串列表，不把 `null` 当空。
- **证据：** Service `TC-F06`。
- **位置：** `internal/foreignkey/index.go` `referenceValues`

### BUG-04 编辑器无法新建外键关系

- **用例：** TC-F07
- **严重级别：** 一般
- **影响：** README 宣称可用外键连表，但用户无法在产品内声明新关系
- **复现：**
  1. `CreateTable` 得到新表。
  2. 在 Service 中查找 `SetForeignKey` / `SetTableForeignKeys` / `UpdateForeignKeys`。
  3. 在列 Schema 对话框中查找「目标表」。
- **期望：** 若 README「使用标量外键或数组外键连接不同数据表」为当前版本能力，则 GUI 或 Service 应能写入 `_tool.foreignKeys`。
- **实际：** 上述 API 不存在；`CreateTable` 只生成 `foreignKeys: {}`；列 Schema 表单无目标表字段。现有样例外键依赖手改源文件。
- **证据：** Service `TC-F07`；`test/README.md` 亦记载此缺口。
- **说明：** 已有外键的选择、校验、跳转、重命名同步、删除保护均通过（TC-F01–F05、T12、G12）。缺口是「从编辑器建立新外键」。

### BUG-05 对外键列设置公式在写入时不拒绝

- **用例：** TC-M08
- **严重级别：** 一般
- **影响：** 违反「外键字段不能设置公式」的写入期约定
- **复现：**
  1. 对 `content.item.ember_blade.effectID` 调用 `SetCellFormula`。
- **期望：** 写入失败（`docs/design.md`：「外键字段不能设置公式」）。
- **实际：** `SetCellFormula` 成功写入 `_tool.formulas`；仅在编译期出现 `foreign key columns cannot have formulas`，并挡住导出。
- **证据：** Service `TC-M08`。
- **位置：** `internal/document/write.go` `SetCellFormula`（不检查外键列）；编译拒绝在 `internal/formula/formula.go`

### BUG-06 目标表损坏时外键误报「ID 不存在」

- **用例：** TC-D06
- **严重级别：** 一般
- **影响：** 诊断误导；损坏表从外键索引中消失
- **复现：**
  1. 破坏 Skyharbor 副本中 `content.effect` 源文件，使其无法 `LoadTable`。
  2. 打开 `content.item` 并编译。
- **期望：** 「目标表当前不可用」，不能误报为目标 ID 不存在（`docs/design.md` §9；`docs/code-quality.md` 亦列为正确性风险）。
- **实际：** 大量 `foreign key references missing row content.effect.burn` 等；损坏表因 `collectDocumentsInto` 在 `LoadTable` 失败时只追加 load 诊断、不进入表列表，外键索引里目标表等于不存在。
- **证据：** Service `TC-D06`。
- **位置：** `internal/workspace/workspace.go` `collectDocumentsInto`

### BUG-07 手动编译仍立刻刷新公式预览

- **用例：** TC-B02
- **严重级别：** 轻微
- **影响：** 「待编译」语义；教程暗示改依赖后需主动编译才看到结果
- **复现：**
  1. `SetCompileMode("manual")`。
  2. 修改 `balance.growth.level_01.baseValue`（或不编译直接 `GetTable` 读公式列）。
- **期望：** 预览暂不更新，直到用户点「编译」。诊断可以推迟。
- **实际：** `withDiagnostics` 在 manual 下会推迟**诊断**合并，但仍然用 `formula.Evaluate` 立刻改写单元格 `Display`。导出仍会先完整编译（TC-B04 通过），不会导出过期值。
- **证据：** Service `TC-B02`。
- **位置：** `internal/workspace/workspace.go` `withDiagnostics`

### BUG-08 保存表导出设置时丢掉 `_export.csv.encoding`

- **用例：** TC-E07
- **严重级别：** 一般
- **影响：** 源文件契约；数组/结构体的显式 JSON encoding 被抹掉
- **复现：**
  1. 打开含 `encoding: {effectIDs: "json", position: "json"}` 的 `content.item`。
  2. `SetTableExportSettings` 只提交 `enabled` + `columns`（例如 `id,name,price`）。
- **期望：** 保留未在 API 模型中表达的 `encoding` 等未知字段；列选择生效。
- **实际：** `document.exportSettingsExpression` 只序列化 `enabled` 和 `columns`，整段替换 `_export.csv`，`encoding` 从源文件消失。本次 CSV 仍因运行时对非字符串 `json.Marshal` 而看起来正确，但源文件配置被破坏。
- **证据：** Service `TC-E07`（CSV 表头正确，源中 encoding 丢失）。
- **位置：** `internal/document/export_write.go` `exportSettingsExpression`

### BUG-09 插入行不按主键稳定排序

- **用例：** TC-X02
- **严重级别：** 一般
- **影响：** 源文件稳定性、协作 diff
- **复现：**
  1. 对表依次 `CreateRow`：先 `zeta` 再 `alpha`。
  2. 读取源文件 `rows` 字段顺序。
- **期望：** 行数据按主键稳定排序（`docs/design.md` §9）。
- **实际：** `insertRow` 只 `append`，源中 `zeta` 仍在 `alpha` 之前。
- **证据：** Service `TC-X02`。
- **位置：** `internal/document/write.go` `insertRow`

---

## 观察项（未升为确认缺陷）

### OBS-01 命名 Schema 枚举列在真实窗口未出现枚举下拉

- **相关用例：** TC-G03 GUI 部分
- **现象：** `content.effect.kind` 引用 `common.#EffectKind`。Service 层读写与非法值诊断通过。真实窗口双击/Enter/F2 未出现 Custom 枚举下拉。
- **可能原因：** `TableGrid` 仅当 `effectiveSchema.kind === "enum"` 时走枚举控件；命名类型可能解析为 `reference`。Playwright mock 直接给 `schema.kind: "enum"`，因此 e2e 通过。
- **建议：** 修复前先确认 `resolveEffectiveSchema` 对枚举 type 的 `kind`。

### OBS-02 表导出设置折叠条在网格下方，手工测试未点开

- **相关用例：** TC-E07 / TC-E08 GUI
- **现象：** `.table-export-settings` 在网格下方。Playwright mock 有覆盖；Service `SetTableExportSettings` 可用。不能据此断定 GUI 表单不可用。

---

## 待 GUI / 环境未完成

下列用例 Service 或 Playwright 已部分覆盖，真实窗口未完整点完，**不记缺陷**：

| ID | 原因 |
|---|---|
| TC-P07 | 未打开工程时菜单项禁用状态未逐项核对 |
| TC-S11 | Schema peek 跳到 usage：Playwright 有接线，真实窗口未点完 |
| TC-S12 | 结构化条件表单全组合：`PrintSchema`/`SetColumnSchema` 已在 TC-G17 验证 |
| TC-D02 / D03 / D04 | 点击诊断跳转：`Navigate` 与诊断数据已在 Service 验证 |
| TC-M09 | 公式栏未改动失焦：Playwright 已覆盖 |

文件选择对话框、打开导出目录的系统文件管理器：本环境无完整桌面集成，不记缺陷。

---

## 非缺陷（产品边界或误报已排除）

- 通用 CUE 编辑、跨表公式、任意嵌套、非 CSV 导出、安装器/文件关联、Git 冲突结构化合并、外部文件监视（README / design.md 明确后续或边界）。
- `price * 3 / 4` 在 `price=241` 时得到 `180.75` 与 `sellPrice: int` 冲突从而挡住导出：校验正确。GUI 测试用的 `~/skyharbor-content` 副本曾被改脏（`ember_blade.price=241`），**仓库内** `docs/examples` 未改。
- 空 Schema 文件现在出现在树中且可 `CreateSchemaDefinition`（`test/README.md` 旧缺口已过时）。TC-S08 通过。
- `CreateTable` 后可通过 `SetTableExportSettings` 导出。TC-E08 通过。
- 四个 example 的 CSV 与 `test/testdata/golden/` 一致。TC-E01 / TC-E02 通过。
- TC-P06 另存为拒绝目标在当前工程内：通过。
- TC-E04 业务错误可保存、挡住导出、不覆盖旧 CSV：通过。
- 删除仍被引用的表/行被阻止：TC-T12 / TC-G12 通过。
- 非法 CUE 不写盘：TC-E05 通过。

---

## 证据索引

命令与脚本日志（不入库）：

- `/opt/cursor/artifacts/qa/go-test.log`
- `/opt/cursor/artifacts/qa/go-test-race.log`
- `/opt/cursor/artifacts/qa/typecheck.log`
- `/opt/cursor/artifacts/qa/playwright.log`
- `/opt/cursor/artifacts/qa/service-results.json`
- `/opt/cursor/artifacts/qa/service-run.log`

GUI 截图（不入库）：

- `/opt/cursor/artifacts/qa/gui/welcome.webp`
- `/opt/cursor/artifacts/qa/gui/open-dialog.webp`
- `/opt/cursor/artifacts/qa/gui/project-item-grid.webp`
- `/opt/cursor/artifacts/qa/gui/formula-bar.webp`
- `/opt/cursor/artifacts/qa/gui/foreign-key-select.webp`
- `/opt/cursor/artifacts/qa/gui/comment-tooltip.webp`
- `/opt/cursor/artifacts/qa/gui/formula-comment-hover.webp`
- `/opt/cursor/artifacts/qa/gui/schema-editor.webp`
- `/opt/cursor/artifacts/qa/gui/theme-light.webp`
- `/opt/cursor/artifacts/qa/gui/theme-dark.webp`
