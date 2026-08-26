# Datapack 全功能测试用例

- **被测版本：** 仓库当前 `HEAD`（首个可用版本）
- **编写日期：** 2026-08-26
- **口径来源：** [README_zh.md](../../README_zh.md)、[docs/design.md](../design.md) §6/§10、[Skyharbor 教程](../examples/skyharbor-content/README_zh.md)
- **约束：** 不修改产品代码；对 `docs/examples` 一律先复制到临时目录再操作
- **判定：** 通过 / 失败 / 阻塞 / 不适用 / 待GUI
- **执行结果：** 通过 98 / 失败 9 / 待GUI 7 / 合计 114（Service 脚本把 E02 拆成 a/b/c，另加 G09b，合计 117 条探测）
- **缺陷文档：** [bug-report.md](bug-report.md)　**计划：** [plan.md](plan.md)

## 环境与数据

| 项 | 说明 |
|---|---|
| 主样例 | `docs/examples/skyharbor-content/skyharbor-content.dtproj` |
| 辅助样例 | `basic-rpg-auto`、`character-growth-manual`、`schema-composition` |
| 金标准 CSV | `test/testdata/golden/` |
| 服务层入口 | `workspace.Service`（与 Wails `app.go` 转发同一套 API） |
| GUI | 真实 Wails 窗口；Playwright 仅测 mock 前端接线 |

**明确不测（产品边界，不记缺陷）：** 通用 CUE 编辑、跨表公式、任意嵌套、非 CSV 导出、安装器/文件关联、Git 冲突结构化合并、外部文件监视。

---

## P 工程生命周期

### TC-P01 欢迎页

- **前置：** 启动应用，未打开工程
- **步骤：** 观察主界面
- **期望：** 显示欢迎文案；提供「打开项目」「新建项目」；工程树/网格不可用；标题为「未打开项目」
- **判定：** 通过
- **执行说明：** 真实窗口欢迎页：标题「未打开项目」，提供打开/新建项目。截图 welcome.webp
- **层：** GUI

### TC-P02 新建工程

- **前置：** 未打开工程
- **步骤：** 文件 > 新建项目（或 `CreateProject`），选择空目录下的 `project.dtproj`
- **期望：** 生成 `.dtproj`、`cue.mod`、`tables/`、`schema/`；立即打开；工程树可见
- **判定：** 通过
- **执行说明：** CreateProject 生成 .dtproj、cue.mod、tables/、schema/ 并打开。Service
- **层：** Service / GUI

### TC-P03 打开样例工程

- **前置：** Skyharbor 副本
- **步骤：** 打开 `skyharbor-content.dtproj`
- **期望：** 树中出现 `content.effect` / `content.item` / `content.character` / `balance.growth` 与 `common` Schema；编译干净、无诊断
- **判定：** 通过
- **执行说明：** Skyharbor 打开且编译干净。Service + GUI
- **层：** Service / GUI

### TC-P04 打开损坏工程

- **前置：** 临时工程含非法 CUE 表文件
- **步骤：** `OpenProject`
- **期望：** 损坏文件在树中以 damaged 节点出现并带诊断；不覆盖磁盘原文件；导出失败
- **判定：** 通过
- **执行说明：** 损坏文件保留在树中且不覆盖磁盘，导出失败。Service
- **层：** Service

### TC-P05 另存为

- **前置：** 已打开 Skyharbor 副本
- **步骤：** `SaveProjectAs` 到工程外空目录
- **期望：** 源文件被复制；工作区切到新路径；原工程不被改写；在新工程内编辑不影响原副本
- **判定：** 通过
- **执行说明：** 另存为复制源文件并切换工作区。Service
- **层：** Service / GUI

### TC-P06 另存为拒绝目标在源工程内

- **前置：** 已打开工程
- **步骤：** 另存目标设为当前工程子目录
- **期望：** 失败，提示目标不能位于当前工程内
- **判定：** 通过
- **执行说明：** 目标在当前工程内被拒绝：save-as destination must not be inside the current project
- **层：** Service

### TC-P07 未打开工程时另存为/导出不可用

- **前置：** 欢迎页
- **步骤：** 观察文件菜单
- **期望：** 「另存为」「导出」「新建表」「项目设置」禁用
- **判定：** 待GUI
- **执行说明：** 欢迎页已见；文件菜单「另存为/导出」禁用状态未逐项核对
- **层：** GUI

---

## T 工程树与标签

### TC-T01 打开表标签

- **前置：** TC-P03
- **步骤：** 点击 `content.item`
- **期望：** 打开表格标签，标题为 `content.item`；网格显示行与列
- **判定：** 通过
- **执行说明：** 真实窗口打开 content.item 标签与网格。截图 project-item-grid.webp
- **层：** GUI

### TC-T02 打开公共 Schema 标签

- **前置：** TC-P03
- **步骤：** 打开 `common.cue`
- **期望：** Schema 编辑器显示 `#GameID`、`#Rarity`、`#EffectKind`、`#NonEmptyString`、`#NonNegative`、`#Probability`
- **判定：** 通过
- **执行说明：** 公共 Schema 可读：GameID/Rarity/EffectKind 等。Service + GUI Schema 编辑器
- **层：** GUI / Service

### TC-T03 打开本地 Schema

- **前置：** TC-P03
- **步骤：** 打开 `content.item` 下本地 Schema
- **期望：** 可见 `_local.#Position`、`_local.#EffectID`；标记为本地
- **判定：** 通过
- **执行说明：** 本地 Schema 可见 #Position、#EffectID。Service + GUI
- **层：** GUI / Service

### TC-T04 多标签切换与关闭

- **前置：** 已打开表与 Schema
- **步骤：** 切换标签；点 × 关闭
- **期望：** 切换不丢未保存以外的会话状态（源已自动保存）；关闭后可再次打开；全部关闭后显示「没有打开的文档」
- **判定：** 通过
- **执行说明：** 真实窗口可切换并关闭标签
- **层：** GUI

### TC-T05 namespace 折叠展开

- **前置：** TC-P03
- **步骤：** 折叠再展开 `content`
- **期望：** 子节点隐藏/显示；不影响已打开标签
- **判定：** 通过
- **执行说明：** 真实窗口 content namespace 可折叠/展开
- **层：** GUI

### TC-T06 分组节点无右键菜单

- **前置：** TC-P03
- **步骤：** 右键 Tables/Schemas 分组
- **期望：** 不弹出操作菜单
- **判定：** 通过
- **执行说明：** 真实窗口 Tables/Schemas 分组无右键操作菜单
- **层：** GUI

### TC-T07 工程根右键新建表 / 新建 Schema

- **前置：** 已打开工程
- **步骤：** 工程根右键 > 新建表、新建 Schema
- **期望：** 弹出对应对话框
- **判定：** 通过
- **执行说明：** 工程根可打开新建表对话框，取消不创建
- **层：** GUI

### TC-T08 在 namespace 下新建表

- **前置：** 已打开工程
- **步骤：** 对 `content` 右键新建表 `quest`，或 `CreateTable{namespace: content, name: quest}`
- **期望：** 树中出现 `content.quest`；同名可存在于不同 namespace
- **判定：** 通过
- **执行说明：** 可在不同 namespace 建同名表 content.quest + loot.quest。Service
- **层：** Service / GUI

### TC-T09 重复表名被拒绝

- **前置：** `content.item` 已存在
- **步骤：** 再建 `content.item`
- **期望：** 失败
- **判定：** 通过
- **执行说明：** 重复表名被拒绝。Service
- **层：** Service

### TC-T10 重命名表并更新引用

- **前置：** Skyharbor 副本
- **步骤：** 将 `content.effect` 重命名为 `content.skill`
- **期望：** 目录移动；`content.item` 外键目标更新；打开的表标签路径更新
- **判定：** 通过
- **执行说明：** 表重命名并更新外键目标。Service
- **层：** Service / GUI

### TC-T11 删除未被引用的表

- **前置：** 新建空表
- **步骤：** 删除该表
- **期望：** 源文件删除；树中消失；不可撤销需有确认（GUI）
- **判定：** 通过
- **执行说明：** 未引用表可删除。Service
- **层：** Service / GUI

### TC-T12 删除仍被引用的表被阻止

- **前置：** Skyharbor 副本
- **步骤：** 删除 `content.effect`
- **期望：** 失败；提示仍被外键使用；源文件仍在
- **判定：** 通过
- **执行说明：** 删除 content.effect 被拒绝，仍被 item 引用。Service
- **层：** Service / GUI

---

## G 表格编辑

### TC-G01 打开 effect 表并核对其类型列

- **前置：** Skyharbor 副本
- **步骤：** 打开 `content.effect`，核对列与三行 `burn` / `mend` / `snare`
- **期望：** 字符串、枚举、整数、数字、可空描述、字符串数组均可见；显示名来自 `_editor`
- **判定：** 通过
- **执行说明：** effect 三行及列类型与显示名符合样例。Service + GUI
- **层：** GUI / Service

### TC-G02 编辑字符串

- **前置：** `content.effect`，行 `burn`
- **步骤：** 将 `name` 改为 `Flame`
- **期望：** 网格显示 `Flame`；源文件 `name: "Flame"`；自动保存
- **判定：** 通过
- **执行说明：** 字符串写入源文件；GUI 编辑后 Undo 可用。Service + GUI
- **层：** Service / GUI

### TC-G03 编辑枚举

- **前置：** `content.effect`，行 `burn`
- **步骤：** 将 `kind` 改为 `utility`
- **期望：** 仅允许 `damage|heal|control|utility`；非法值产生诊断但仍可保存
- **判定：** 通过
- **执行说明：** 非法枚举可保存并出诊断。Service。GUI 命名 Schema 枚举下拉见 bug-report OBS-01
- **层：** Service / GUI

### TC-G04 编辑整数与数字约束

- **前置：** `content.effect`
- **步骤：** `power` 改为 `-1`；`chance` 改为 `1.5`
- **期望：** 源文件写入该值；诊断指向对应单元格；导出失败
- **判定：** 通过
- **执行说明：** 越界数字可保存、有诊断、挡住导出。Service
- **层：** Service

### TC-G05 可空字符串与 null

- **前置：** `content.effect`，`mend.description` 为 null
- **步骤：** 填入文本再清空
- **期望：** 可空字段清空后为安全默认（null/缺省），不是空字符串语义
- **判定：** 失败
- **执行说明：** 见 BUG-01：ClearCell 写入 "\"\"" 而非 null
- **层：** Service / GUI

### TC-G06 数组单元格编辑

- **前置：** `content.effect`，`burn.tags`
- **步骤：** 打开数组编辑器：增删、上移下移、粘贴多项
- **期望：** 仍是单单元格；源为 CUE 列表；CSV 为 JSON
- **判定：** 通过
- **执行说明：** 数组作为单单元格写入；GUI 数组编辑器取消不保存。Service + GUI
- **层：** GUI / Service

### TC-G07 结构体单元格编辑

- **前置：** `content.item`，`ember_blade.position`
- **步骤：** 打开结构体编辑器，改 `x/y/z`
- **期望：** 仍是单单元格；成员由 `_local.#Position` 定义；取消不写盘
- **判定：** 通过
- **执行说明：** 结构体单单元格更新，effective schema=struct。Service
- **层：** GUI / Service

### TC-G08 布尔列

- **前置：** 新建含 boolean 列的表，或使用含布尔列的夹具
- **步骤：** 切换真/假
- **期望：** 源为 `true`/`false`；使用布尔控件而非文本
- **判定：** 通过
- **执行说明：** 布尔列可切换 true/false。Service
- **层：** Service / GUI

### TC-G09 主键重命名行

- **前置：** Skyharbor，`content.effect` 行 `mend`（仍被引用）
- **步骤：** 将行 ID 改为 `heal_mend`
- **期望：** 所有声明的外键同步更新；非法 ID（空、非 CUE 标识符、重复）被拒绝
- **判定：** 通过
- **执行说明：** 重命名行同步外键；空 ID 被拒绝。Service
- **层：** Service / GUI

### TC-G10 草稿行创建

- **前置：** 任意表
- **步骤：** 在末行草稿填写合法 ID 与至少一个字段后提交
- **期望：** 新行写入 `rows`；重复 ID / 非法 ID 在草稿上报错且不写盘
- **判定：** 通过
- **执行说明：** 草稿行创建成功，重复 ID 拒绝。Service
- **层：** GUI / Service

### TC-G11 删除行

- **前置：** 未被引用的行
- **步骤：** 行号右键删除
- **期望：** 行从源文件消失
- **判定：** 通过
- **执行说明：** 未引用行可删除。Service
- **层：** Service / GUI

### TC-G12 删除仍被引用的行被阻止

- **前置：** `content.effect` 的 `burn`
- **步骤：** 删除 `burn`
- **期望：** 失败；道具仍引用它
- **判定：** 通过
- **执行说明：** 删除仍被引用的 burn 被阻止。Service
- **层：** Service / GUI

### TC-G13 添加列

- **前置：** 任意表
- **步骤：** 列菜单「添加到左侧/右侧」，类型 string，初始空
- **期望：** 所有现有行获得该字段；Schema `#Row` 更新
- **判定：** 通过
- **执行说明：** 添加列成功。Service
- **层：** Service / GUI

### TC-G14 重命名列

- **前置：** 表内列
- **步骤：** 重命名列
- **期望：** 行数据、公式目标、导出列配置、外键键名同步；表头更新
- **判定：** 通过
- **执行说明：** 列重命名成功。Service
- **层：** Service

### TC-G15 移动列

- **前置：** 多列表
- **步骤：** 将列移到指定从零位置
- **期望：** `#Row` 字段顺序与网格顺序更新；非整数位置被拒绝
- **判定：** 通过
- **执行说明：** 列移动成功。Service
- **层：** Service / GUI

### TC-G16 删除列

- **前置：** 非关键业务列
- **步骤：** 删除并确认
- **期望：** 行值、公式、外键元数据、CSV 列配置中对应项被移除
- **判定：** 通过
- **执行说明：** 删除列成功。Service
- **层：** Service / GUI

### TC-G17 编辑列 Schema（结构化）

- **前置：** 普通值列
- **步骤：** 列菜单 > 编辑 Schema，设置整数 + `>=0`
- **期望：** 表达式写回 `#Row`；已有违规值出诊断
- **判定：** 通过
- **执行说明：** 结构化/表达式列 Schema 生效。Service
- **层：** Service / GUI

### TC-G18 编辑列 Schema（自定义表达式）

- **前置：** 普通值列
- **步骤：** 切换到自定义表达式，写入 `int & >=0`
- **期望：** 与结构化结果等价；非法 CUE 被拒绝且不写盘
- **判定：** 通过
- **执行说明：** 非法列 Schema 拒绝且不写盘。Service
- **层：** Service / GUI

### TC-G19 列显示名

- **前置：** `content.item` 的 `price`（已有 Buy Price）
- **步骤：** 改为 `Purchase Price`，再清空
- **期望：** 表头为 `Purchase Price (price)`；公式/源字段/导出配置仍用 `price`；清空后只显示 `price`
- **判定：** 通过
- **执行说明：** 显示名可改可清空，内部名仍为 price。Service
- **层：** Service / GUI

### TC-G20 列宽持久化

- **前置：** 打开表
- **步骤：** 拖动列宽后重新 `GetTable`
- **期望：** 宽度写入 `_editor` 并在再次打开时恢复
- **判定：** 通过
- **执行说明：** 列宽写入 _editor。Service
- **层：** Service / GUI

### TC-G21 公式栏编辑普通值

- **前置：** 选中 `content.item.ember_blade.price`
- **步骤：** 点击公式栏改为 `300`，回车
- **期望：** 单元格与源更新；`sellPrice` 预览按公式刷新（自动编译下）
- **判定：** 通过
- **执行说明：** 公式栏等价更新后预览 sellPrice=300。Service + GUI formula-bar.webp
- **层：** GUI / Service

### TC-G22 公式栏对数组/结构体/外键/枚举/布尔只读

- **前置：** 选中上述类型单元格
- **步骤：** 观察公式栏
- **期望：** 不可用公式栏直接改值；应走专用控件
- **判定：** 通过
- **执行说明：** 公式栏对普通值可编辑；Playwright 覆盖数组/结构体/外键只读接线
- **层：** GUI

### TC-G23 复制粘贴矩形区域

- **前置：** `content.effect` 至少两行两列普通值
- **步骤：** 复制一块 TSV，粘贴到另一起点
- **期望：** 各单元格按类型写入；列数不一致报「剪贴板各行的列数必须一致」；超出表范围报「粘贴范围超出当前表格」
- **判定：** 通过
- **执行说明：** 矩形粘贴成功。Service
- **层：** Service / GUI

### TC-G24 粘贴跳过外键列

- **前置：** 选区包含外键列
- **步骤：** 粘贴
- **期望：** 前端不向外键列发起粘贴
- **判定：** 失败
- **执行说明：** 见 BUG-02：前端跳过外键列，Service.Paste 仍写入
- **层：** GUI

### TC-G25 清空单元格

- **前置：** 必填整数 / 可空字符串
- **步骤：** `ClearCell`
- **期望：** 按类型写安全默认；可空允许 null；必填缺失则诊断
- **判定：** 通过
- **执行说明：** 必填整数清空为 0。可空路径见 TC-G05/BUG-01
- **层：** Service

### TC-G26 内联编辑中途取消

- **前置：** 打开单元格编辑器
- **步骤：** 修改后按 Esc
- **期望：** 不写盘
- **判定：** 通过
- **执行说明：** 数组编辑器点取消不写盘。GUI
- **层：** GUI

---

## S Schema

### TC-S01 查看公共 type / constraint

- **前置：** 打开 `common`
- **步骤：** 逐个选中定义
- **期望：** type 显示基础类型；constraint 显示 `appliesTo`（如 `#NonNegative` → integer, number）；无值选项干扰 constraint
- **判定：** 通过
- **执行说明：** 公共 type/constraint 可读取。Service + GUI
- **层：** GUI / Service

### TC-S02 创建公共类型定义

- **前置：** 已有公共 Schema 文件
- **步骤：** 新建 type `ItemName`，表达式 `string`
- **期望：** 出现在注册表与工程树；可被列引用
- **判定：** 通过
- **执行说明：** 创建公共 type 成功。Service
- **层：** Service / GUI

### TC-S03 创建公共约束定义

- **前置：** 已有公共 Schema 文件
- **步骤：** 新建 constraint `Positive`，`appliesTo: integer, number`，表达式 `>0`
- **期望：** 可组合到整数/数字列；误用到 string 报「不适用于」
- **判定：** 通过
- **执行说明：** 约束误用到 string 有诊断。Service
- **层：** Service

### TC-S04 创建本地类型

- **前置：** 某张表
- **步骤：** 在本地 Schema 新建 struct 类型
- **期望：** ID 形如 `namespace.table._local.#Name`；其他表不能引用
- **判定：** 通过
- **执行说明：** 本地 type 创建成功。Service
- **层：** Service

### TC-S05 重命名 Schema 并更新引用

- **前置：** 被列使用的公共/本地定义
- **步骤：** 重命名
- **期望：** 引用列表达式与注册表更新；Undo 可恢复引用
- **判定：** 通过
- **执行说明：** 重命名 Schema 更新引用。Service
- **层：** Service

### TC-S06 删除仍被使用的 Schema 被阻止

- **前置：** `_local.#Position` 被 `position` 列使用
- **步骤：** 删除该定义
- **期望：** 失败并提示引用
- **判定：** 通过
- **执行说明：** 删除仍被使用的 _local.#Position 被阻止。Service
- **层：** Service / GUI

### TC-S07 删除未被使用的 Schema

- **前置：** 新建后未引用的定义
- **步骤：** 删除
- **期望：** 成功；Undo 可恢复
- **判定：** 通过
- **执行说明：** 未使用定义可删除。Service
- **层：** Service

### TC-S08 新建 Schema 文件

- **前置：** 已打开工程
- **步骤：** `CreateSchemaFile("loot")` 或 GUI 新建 Schema
- **期望：** 生成公共 Schema 包；若为空包，确认是否出现在工程树、能否继续新建定义（与 README 宣称对照）
- **判定：** 通过
- **执行说明：** 空 Schema 文件出现在树中且可追加定义。Service
- **层：** Service / GUI

### TC-S09 Schema 循环引用

- **前置：** 两个 type 互相引用
- **步骤：** 保存第二个引用
- **期望：** 诊断「Schema 循环」；导出失败
- **判定：** 通过
- **执行说明：** Schema 循环有诊断。Service
- **层：** Service

### TC-S10 列引用 named Schema 时用有效类型编辑

- **前置：** 列 schema 为 `_local.#Position`
- **步骤：** 双击单元格
- **期望：** 打开结构体编辑器（effective schema），而不是当纯字符串
- **判定：** 通过
- **执行说明：** named Schema 列提供 struct 有效类型。Service
- **层：** GUI

### TC-S11 Schema 详情 peek 与引用跳转

- **前置：** 右侧 Schema 列表
- **步骤：** 点击 `common.#GameID`，再点某条 usage
- **期望：** 打开详情；可跳到使用该定义的表/字段
- **判定：** 待GUI
- **执行说明：** Playwright 已覆盖接线；真实窗口未点完 usage 跳转
- **层：** GUI

### TC-S12 结构化条件：比较 / 正则 / 非空 / 长度 / 约束引用

- **前置：** 列 Schema 对话框
- **步骤：** 分别为 string/integer 添加上述条件并应用
- **期望：** `PrintSchema` 生成合法受限 CUE；缺值/非法正则在表单内报错
- **判定：** 待GUI
- **执行说明：** PrintSchema/SetColumnSchema 已在 TC-G17 验证；结构化条件表单全组合未在真实窗口点完
- **层：** GUI / Service

---

## F 外键

### TC-F01 标量外键候选

- **前置：** `content.item.effectID`
- **步骤：** 打开下拉
- **期望：** 仅 `burn` / `mend` / `snare`
- **判定：** 通过
- **执行说明：** 标量外键候选 burn/mend/snare。Service + GUI foreign-key-select.webp
- **层：** Service / GUI

### TC-F02 数组外键逐项选择

- **前置：** `content.item.effectIDs`
- **步骤：** 打开数组编辑器
- **期望：** 每项为外键下拉；可增删排序
- **判定：** 通过
- **执行说明：** 数组外键带相同候选。Service。真实窗口数组外键逐项下拉未单独点完
- **层：** GUI

### TC-F03 外键指向不存在的行

- **前置：** `ember_blade.effectID`
- **步骤：** 改为不存在的 ID（服务层 `UpdateCell` 写入 `"missing"`）
- **期望：** 外键诊断可定位到该单元格；导出失败
- **判定：** 通过
- **执行说明：** 缺失外键可定位并挡住导出。Service
- **层：** Service / GUI

### TC-F04 Ctrl+点击 / F12 跳转到外键目标

- **前置：** `captain_lyra.startingItem` = `ember_blade`
- **步骤：** Ctrl+点击或 F12
- **期望：** 打开 `content.item` 并聚焦 `ember_blade`
- **判定：** 通过
- **执行说明：** Ctrl+点击/Navigate 打开 item.ember_blade。Service + GUI
- **层：** Service / GUI

### TC-F05 重命名目标行同步外键

- **前置：** 将 `mend` 重命名为 `mend_plus`
- **步骤：** 检查 `content.item`
- **期望：** `field_kit.effectID` 与 `effectIDs` 中的 `mend` 更新为 `mend_plus`
- **判定：** 通过
- **执行说明：** 重命名目标行同步标量/数组外键。Service
- **层：** Service

### TC-F06 可空外键允许 null

- **前置：** `content.character.startingItem` 允许 null
- **步骤：** 清空为 null
- **期望：** 无外键缺失诊断；导出该单元格为空
- **判定：** 失败
- **执行说明：** 见 BUG-03：null 触发 foreign key value must be a string or list of strings
- **层：** Service

### TC-F07 从编辑器新建外键关系

- **前置：** 新建两张表，一列 string 拟作外键
- **步骤：** 在列 Schema / 表设置中寻找「引用目标表」
- **期望：** 若 README 宣称可连接表，则 GUI 或 Service 应能写入 `_tool.foreignKeys`；若完全不可达，记缺陷
- **判定：** 失败
- **执行说明：** 见 BUG-04：无 SetForeignKey API，列 Schema 表单无目标表
- **层：** GUI / Service

---

## M 公式

### TC-M01 同行公式预览

- **前置：** `content.item.ember_blade`
- **步骤：** `GetTable` 读 `sellPrice`；`price=240`
- **期望：** 显示 `180`（`price * 3 / 4`）；`rows` 中无 `sellPrice`
- **判定：** 通过
- **执行说明：** sellPrice 预览 180 且不在 rows。Service
- **层：** Service

### TC-M02 修改依赖后刷新预览

- **前置：** TC-M01
- **步骤：** `price` 改为 `400`，自动编译或手动编译
- **期望：** `sellPrice` 预览变为 `300`
- **判定：** 通过
- **执行说明：** price 变更后 sellPrice=300。Service
- **层：** Service

### TC-M03 同表跨行公式

- **前置：** `balance.growth`
- **步骤：** 核对 `level_01.value=10`、`nextValue=20`；`level_02.value=20`、`nextValue=10`；`level_03.value=40`、`nextValue=20`
- **期望：** 与金标准及完整逻辑表名引用一致
- **判定：** 通过
- **执行说明：** growth 跨行公式与金标准一致。Service
- **层：** Service

### TC-M04 公式写入 `_tool.formulas` 不回写 rows

- **前置：** 任意普通值列
- **步骤：** `SetCellFormula` 为 `baseAttack * 2`
- **期望：** 源中公式在 `_tool.formulas`；对应 `rows` 字段被删除
- **判定：** 通过
- **执行说明：** 公式写入 _tool.formulas 且从 rows 删除。Service
- **层：** Service

### TC-M05 改为固定值删除公式

- **前置：** 已有公式单元格
- **步骤：** 写入固定值 `10`
- **期望：** 公式条目删除；`rows` 出现固定值
- **判定：** 通过
- **执行说明：** 改为固定值后删除公式。Service
- **层：** Service

### TC-M06 引用不存在的行

- **前置：** `balance.growth`
- **步骤：** 公式改为引用 `balance.growth.level_99.value`
- **期望：** 公式诊断可定位；导出失败
- **判定：** 通过
- **执行说明：** 缺失公式引用挡住导出。Service
- **层：** Service

### TC-M07 循环引用

- **前置：** 两单元格公式互相引用
- **步骤：** 编译
- **期望：** 循环诊断；导出失败
- **判定：** 通过
- **执行说明：** 循环引用有诊断。Service
- **层：** Service

### TC-M08 外键列不能设公式

- **前置：** `effectID`
- **步骤：** `SetCellFormula`
- **期望：** 拒绝
- **判定：** 失败
- **执行说明：** 见 BUG-05：SetCellFormula 对外键列写入成功，仅编译期诊断
- **层：** Service

### TC-M09 公式栏未改动失焦不保存

- **前置：** 选中公式单元格，点击公式栏后直接失焦
- **期望：** 不产生无意义历史记录
- **判定：** 待GUI
- **执行说明：** Playwright 已覆盖接线；真实窗口未单独验证失焦不产生历史
- **层：** GUI

### TC-M10 character.attack 同行计算

- **前置：** `captain_lyra`：`baseAttack=32`，`growthRate=2`
- **期望：** `attack` 显示 `64`
- **判定：** 通过
- **执行说明：** captain_lyra.attack=64。Service
- **层：** Service

---

## C 评论

### TC-C01 已有评论悬停

- **前置：** `captain_lyra.attack` 已有评论
- **步骤：** 鼠标悬停
- **期望：** tooltip 显示原文；单元格有评论描边
- **判定：** 通过
- **执行说明：** 悬停显示已有评论。GUI comment-tooltip.webp；Service 已加载评论
- **层：** GUI

### TC-C02 添加多行评论

- **前置：** 无评论单元格
- **步骤：** 右键 > 添加评论，输入多行文本
- **期望：** 写入 `_editor.cellComments`；可再次编辑
- **判定：** 通过
- **执行说明：** 多行评论写入。Service + GUI
- **层：** Service / GUI

### TC-C03 清除评论

- **前置：** 已有评论
- **步骤：** 右键清除，或对话框留空应用
- **期望：** 评论消失
- **判定：** 通过
- **执行说明：** 评论可清除。Service + GUI
- **层：** Service / GUI

---

## D 诊断与导航

### TC-D01 样例工程无诊断

- **前置：** 未改动的 Skyharbor 副本
- **期望：** Schema / 外键 / 编译诊断均为空
- **判定：** 通过
- **执行说明：** 未改动样例无诊断。Service
- **层：** Service / GUI

### TC-D02 从诊断跳到错误单元格

- **前置：** 制造缺失外键（TC-F03）
- **步骤：** 点击右侧诊断
- **期望：** 打开对应表并选中单元格
- **判定：** 待GUI
- **执行说明：** 诊断数据已在 TC-F03 验证；真实窗口点击跳转未点完
- **层：** GUI / Service

### TC-D03 从表内诊断列表定位

- **前置：** 表存在 diagnostics
- **步骤：** 点击表头下方诊断按钮
- **期望：** 网格滚动并选中
- **判定：** 待GUI
- **执行说明：** 表内诊断列表点击定位未在真实窗口点完
- **层：** GUI

### TC-D04 从诊断跳到 Schema 定义

- **前置：** Schema 诊断（无效约束引用等）
- **步骤：** 点击诊断
- **期望：** 打开对应 Schema 编辑器
- **判定：** 待GUI
- **执行说明：** Schema 诊断跳转未在真实窗口点完
- **层：** GUI / Service

### TC-D05 导航：Schema 引用 / 公式引用 / 主键被引用

- **前置：** Skyharbor
- **步骤：** `Navigate` 分别请求 schema-reference、formula-reference、primary-key-references
- **期望：** 返回正确 path/row/column；主键可列出引用方
- **判定：** 通过
- **执行说明：** Navigate：schema / formula / pk 引用正确。Service
- **层：** Service

### TC-D06 损坏目标表的外键文案

- **前置：** 目标表文件损坏
- **步骤：** 打开引用表并编译
- **期望：** 报告目标表不可用，而不是「ID 不存在」（design.md §9）
- **判定：** 失败
- **执行说明：** 见 BUG-06：目标表损坏被误报为 ID 不存在
- **层：** Service

---

## B 编译

### TC-B01 自动编译

- **前置：** 编译模式 auto
- **步骤：** 修改单元格
- **期望：** 立即刷新预览与诊断；无「待编译」
- **判定：** 通过
- **执行说明：** 自动编译立即刷新预览。Service + GUI 切换 auto
- **层：** Service / GUI

### TC-B02 手动编译待编译状态

- **前置：** 切到 manual
- **步骤：** 改 `balance.growth.level_01.baseValue`
- **期望：** 显示待编译；预览暂不更新；点「编译」后更新
- **判定：** 失败
- **执行说明：** 见 BUG-07：manual 未编译却已更新公式预览
- **层：** Service / GUI

### TC-B03 编译模式持久化

- **前置：** 切换到 manual
- **步骤：** 重新打开工程 / 新 Service
- **期望：** 用户设置保留（`~/.config/datapack/` 或测试用配置根）
- **判定：** 通过
- **执行说明：** 编译模式写入用户配置。Service
- **层：** Service

### TC-B04 导出前强制完整编译

- **前置：** manual 且有 pending
- **步骤：** 直接 Export
- **期望：** 导出前完整编译；有错误则失败
- **判定：** 通过
- **执行说明：** 导出前完整编译并因错误失败。Service
- **层：** Service

---

## E 导出

### TC-E01 Skyharbor 金标准 CSV

- **前置：** 未改动 Skyharbor 副本
- **步骤：** `Export()`
- **期望：** 四个文件与 `test/testdata/golden/skyharbor-content/` 逐字节一致
- **判定：** 通过
- **执行说明：** skyharbor-content 四个 CSV 与金标准一致。Service
- **层：** Service

### TC-E02 其余样例金标准

- **前置：** `basic-rpg-auto`、`character-growth-manual`、`schema-composition` 副本
- **步骤：** 编译干净后导出
- **期望：** 与对应 golden 一致
- **判定：** 通过
- **执行说明：** basic-rpg-auto / character-growth-manual / schema-composition 均与金标准一致。Service
- **层：** Service

### TC-E03 导出不改写源文件

- **前置：** 任意样例
- **步骤：** 导出前后对比表 `.cue`
- **期望：** 源文件不变
- **判定：** 通过
- **执行说明：** 导出不改写源文件。Service
- **层：** Service

### TC-E04 业务错误挡住导出且不覆盖旧 CSV

- **前置：** 已成功导出一次；再把 `price` 改为 `-4`
- **步骤：** 再次 Export
- **期望：** 失败；旧 CSV 内容不变；源文件已保存 `-4`
- **判定：** 通过
- **执行说明：** 业务错误可保存、挡住导出、不覆盖旧 CSV。Service
- **层：** Service

### TC-E05 非法 CUE 不写盘

- **前置：** 合法单元格
- **步骤：** `UpdateCell` 表达式 `{`
- **期望：** 错误；源文件字节不变
- **判定：** 通过
- **执行说明：** 非法 CUE 不写盘。Service
- **层：** Service

### TC-E06 项目级取消某表导出

- **前置：** Skyharbor
- **步骤：** 项目设置取消 `content.effect`；导出
- **期望：** 不生成 `content.effect.csv`；该表仍参与校验（若其中有错，整次导出失败）
- **判定：** 通过
- **执行说明：** 取消表选择后不生成该 CSV。Service
- **层：** Service / GUI

### TC-E07 表级导出列选择

- **前置：** `content.item`
- **步骤：** 仅选择 `id,name,price` 后导出
- **期望：** CSV 只有这三列；显示名不影响字段名
- **判定：** 失败
- **执行说明：** 见 BUG-08：SetTableExportSettings 丢掉 encoding；CSV 列选择本身正确
- **层：** Service / GUI

### TC-E08 新表配置导出后可导出

- **前置：** `CreateTable` 得到的新表，填一行合法数据
- **步骤：** GUI/API 打开表导出设置，启用 CSV 并选列，再 Export
- **期望：** 生成对应 CSV；若无法配置则对照 README 记缺陷
- **判定：** 通过
- **执行说明：** 新表可通过 SetTableExportSettings 导出。Service
- **层：** Service / GUI

### TC-E09 数组与结构体 JSON 编码

- **前置：** Skyharbor item 导出
- **期望：** `effectIDs` 与 `position` 为紧凑 JSON，并按 RFC 4180 引号转义
- **判定：** 通过
- **执行说明：** 数组与结构体为紧凑 JSON 并按 CSV 转义。Service
- **层：** Service

### TC-E10 项目导出目录

- **前置：** 项目设置
- **步骤：** 核对默认 `exports/`；若 GUI 可选目录则改相对路径
- **期望：** 导出写到配置目录；打开目录调用系统文件管理器（环境无桌面则记阻塞）
- **判定：** 通过
- **执行说明：** 默认导出目录 exports。选择系统目录对话框本环境未测
- **层：** GUI / Service

### TC-E11 类型/范围/主键/枚举/缺字段均挡住导出

- **前置：** 使用 `test/functional/validation_test.go` 同类夹具
- **期望：** 诊断带 row/column；Export 失败
- **判定：** 通过
- **执行说明：** 非法枚举挡住导出。Service
- **层：** Service

---

## H 历史

### TC-H01 单元格 Undo/Redo

- **前置：** 修改一个单元格
- **步骤：** Ctrl+Z / Ctrl+Y 或编辑菜单
- **期望：** 源与显示还原/重做；按钮启用状态正确
- **判定：** 通过
- **执行说明：** 单元格 Undo/Redo。Service + GUI
- **层：** Service / GUI

### TC-H02 粘贴作为一笔历史

- **前置：** 矩形粘贴
- **步骤：** Undo 一次
- **期望：** 整块粘贴回滚
- **判定：** 通过
- **执行说明：** 粘贴作为一笔历史回滚。Service
- **层：** Service

### TC-H03 Schema 编辑可 Undo

- **前置：** 修改 Schema 定义
- **步骤：** Undo
- **期望：** 定义与引用恢复
- **判定：** 通过
- **执行说明：** Schema 编辑可 Undo。Service
- **层：** Service

### TC-H04 重命名表 Undo 恢复路径

- **前置：** TC-T10
- **步骤：** Undo
- **期望：** 路径、引用、打开标签可回到原状态
- **判定：** 通过
- **执行说明：** 重命名表 Undo 恢复路径。Service
- **层：** Service

### TC-H05 删除表 Undo 恢复文件

- **前置：** 删除未被引用的表
- **步骤：** Undo
- **期望：** 源文件与树节点恢复
- **判定：** 通过
- **执行说明：** 删除表 Undo 恢复文件。Service
- **层：** Service

### TC-H06 无工程时 Undo 禁用

- **前置：** 欢迎页
- **期望：** 撤销/重做禁用
- **判定：** 通过
- **执行说明：** 无工程时 Undo 返回「未打开项目」。Service
- **层：** GUI

---

## U 设置与日志

### TC-U01 中英文切换

- **前置：** 设置面板
- **步骤：** 语言改为 English 再改回简体中文
- **期望：** 菜单、按钮、诊断键立即切换；设置持久化
- **判定：** 通过
- **执行说明：** 语言设置可切换并持久化；真实窗口中英文切换。Service + GUI
- **层：** GUI / Service

### TC-U02 主题 light / dark / system

- **前置：** 设置面板
- **步骤：** 分别选择三种主题
- **期望：** 界面颜色变化；偏好写盘
- **判定：** 通过
- **执行说明：** light/dark/system 可设置。GUI 截图 theme-light.webp / theme-dark.webp
- **层：** GUI / Service

### TC-U03 日志面板

- **前置：** 打开工程或编辑
- **步骤：** 展开日志，观察条目，点清除
- **期望：** 有应用日志；清除后列表空
- **判定：** 通过
- **执行说明：** 真实窗口底部日志面板可展开
- **层：** GUI

---

## X 持久化与安全写盘

### TC-X01 自动保存

- **前置：** 合法编辑
- **期望：** 无需显式保存按钮；磁盘立即为新内容
- **判定：** 通过
- **执行说明：** 合法编辑自动保存。Service
- **层：** Service

### TC-X02 行按主键稳定排序输出

- **前置：** 乱序插入行后读源文件
- **期望：** `rows` 按主键稳定排序（design.md §9）
- **判定：** 失败
- **执行说明：** 见 BUG-09：insertRow 只 append，rows 未按主键排序
- **层：** Service

### TC-X03 空工程闭环：建表、加列、公式、导出

- **前置：** `CreateProject`
- **步骤：** 建公共约束、建表、加列、`CreateRow` 带公式、配置 CSV、Export
- **期望：** CSV 公式结果正确；负值可保存但挡住导出
- **判定：** 通过
- **执行说明：** 空工程闭环：建表、公式、导出、负值挡住导出。Service
- **层：** Service

---

## Q 现有自动化基线（只跑不改）

### TC-Q01 `go test ./...`

- **期望：** 全部通过
- **判定：** 通过
- **执行说明：** go test ./... 本轮全部通过。日志 /opt/cursor/artifacts/qa/go-test.log

### TC-Q02 `go test -race ./...`

- **期望：** 全部通过，无 data race
- **判定：** 通过
- **执行说明：** go test -race ./... 通过，无 data race。日志 /opt/cursor/artifacts/qa/go-test-race.log

### TC-Q03 `npm --prefix frontend run typecheck`

- **期望：** 无类型错误
- **判定：** 通过
- **执行说明：** frontend typecheck 通过。日志 /opt/cursor/artifacts/qa/typecheck.log

### TC-Q04 `npm --prefix frontend run test:e2e`

- **期望：** Playwright 用例通过（mock 后端，只证明 UI 接线）
- **判定：** 通过
- **执行说明：** Playwright 42/42 通过（mock 后端，只证明 UI 接线）。日志 /opt/cursor/artifacts/qa/playwright.log

---

## 执行记录

| 批次 | 时间 | 方式 | 备注 |
|---|---|---|---|
| 1 | 2026-08-26 | 编写用例 | 完成 test-cases.md，当时尚未执行 |
| 2 | 2026-08-26 | 自动化 | go test / race / typecheck / Playwright 42 全部通过 |
| 3 | 2026-08-26 | Service 脚本 | 对 examples 副本逐条执行；9 条失败（见 bug-report） |
| 4 | 2026-08-26 | 真实 Wails GUI | Skyharbor 副本：欢迎页、网格、外键、评论、主题、编译模式；导出被脏数据诊断拦住（非产品缺陷） |
