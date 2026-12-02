# 项目看板约定

本文约定 biorchestra 跨仓工作看板（Project #1，标题 `Biorchestra`）的使用方式。看板是七
个私有仓唯一的工作面，所有需要跟踪的工作都在这里出现；仓库里的 issue 是工作单元本身，
看板只是它们的聚合视图。

## 目的与边界

- 看板负责跨仓的排期、状态与优先级，不承载方案正文。方案写在 issue 或 ADR 里。
- ADR 是决策的真源：已经拍板的技术取舍以 ADR 为准，issue 只引用、不复述。
- issue 是工作单元：一件事一个 issue，类型用 Issue Type 表达，不用标签代替。
- 个人本地文档不属于团队工作面，不进入看板，也不被 issue、PR 或仓库文档引用。
- 看板字段只描述“现在处于什么状态、值不值得先做”，不替代完成标准。

## 状态机与流转

`Backlog → Todo → In progress → In review → Done`

| 状态 | 进入条件 |
| --- | --- |
| Backlog | 已登记、描述完整，但尚未排入迭代 |
| Todo | 已排入当前迭代，完成标准明确，可以随时开工 |
| In progress | 有人正在做，分支已开 |
| In review | PR 已开，等待评审或 CI |
| Done | PR 已合并并验证，或工作以其他方式完成并记录结论 |

- 状态由内置 workflow 与 PR 联动：issue 加入看板进 Backlog，PR 写 `Closes` 关联后流转，
  PR 合并后自动 Done。手工拖动只用于纠正自动流转的偏差。
- 同一时刻 `In progress` 不超过 3 项。超出说明在制品过多，先合并或拆小，再开新项。
- 被阻塞的项不离开原状态，加 `blocked` 标签并在正文写明阻塞项与解除条件。

## 字段词典

| 字段 | 含义 | 取值标准 |
| --- | --- | --- |
| Priority | 相对紧迫度 | P0 阻断发布或有安全/数据风险，立即处理；P1 本迭代必做；P2 下个迭代；P3 有空再做 |
| Size | 预估工作量 | XS 小于 1 小时；S 半天内；M 1–2 天；L 3–5 天；XL 超过 5 天，必须先拆分 |
| Area | 主要影响区域 | server / web / contracts / tool-runtime / deploy-ci / security-license / docs，单选 |
| Iteration | 所属迭代 | 两周一个迭代；未排期的项留空，不预填远期迭代 |
| Target date | 期望完成日 | 只给有外部承诺或发版节点的项填写，其余留空 |

- Priority 与 Size 在登记后一周内补齐；`Triage` 视图用来发现缺失项。
- Size 为 XL 的项不能进入 Todo，先拆成可独立验收的子任务。

## Issue Type 与标签的分工

- 可用的 Issue Type 只有 `Task`、`Bug`、`Feature`，一个 issue 只有一个类型。
- Epic 用组合约定表达：标题前缀 `[Epic]` + 标签 `epic`，子任务用 sub-issues 挂接。
- 决策用组合约定表达：标题前缀 `[决策]` + 标签 `needs-decision`，结论落到 ADR 或
  issue 结论里。
- 若日后获得 Issue Type 管理权限，可增设 `Epic` 与 `Decision` 类型，届时再把对应表单的
  `type` 切换过去。
- 标签表达状态或属性，不表达类型：
  - `blocked`：被外部条件阻塞，正文写明阻塞项。
  - `needs-decision`：等用户或架构拍板。
  - `epic`：Epic 工作项的标识，与标题前缀 `[Epic]` 同时使用。
  - `license-gate`：受许可审计红线约束，合并前必须确认许可条件。
  - `tech-debt`：不改变行为的结构性债务。
  - `security`：安全相关，优先级至少 P1。
- 不要新建 `type:*` 标签；类型信息已经在 Issue Type 里。

## Epic 与 sub-issues

- Epic 通过 `[Epic]` 标题前缀与 `epic` 标签识别，Issue Type 仍为 `Task`。
- Epic 统一放在 `biorchestra/platform`，作为跨仓工作的挂载点。
- 子 issue 可以位于任意仓库，通过 sub-issues 挂到 Epic 下；不在 Epic 正文维护勾选清单，
  避免正文与真实状态不一致。
- 子 issue 关闭后，Epic 的进度由 sub-issues progress 自动汇总；全部子 issue 完成且满足
  完成判据后才关闭 Epic。

## 工作项生命周期

1. 登记：用 Issue Form 创建，选择正确类型；表单会自动把 issue 加入看板。
2. 分级：补 Priority、Size、Area；需要拍板的加 `needs-decision`，受许可约束的加
   `license-gate`。
3. 排入迭代：进入 Todo 前确认完成标准可验证、Size 不超过 L。
4. 开 PR：分支从 `main` 切出，PR 正文写 `Closes #N`；跨仓写
   `Closes biorchestra/<repo>#N`。
5. 合并：squash 合并并删除分支，issue 自动进入 Done；未自动流转时手工校正。
6. 发版：release 说明里引用本次包含的 issue 编号，形成版本到工作项的追溯。

## 与质量铁律的对应关系

- 先验证后提交：PR 的验证证据写真实命令与结果，未验证项必须列明。
- CI 全绿才合并；跳过或忽略失败的检查视为未完成。
- 禁止修改测试用例来凑通过；确需改测试时，在 PR 里说明需求依据。
- 及时合并、合并后删除分支；长期挂着的 PR 视为在制品积压。
- 视觉偏差也是缺陷：与设计稿或既有风格不一致，按 Bug 登记并修复。

## 迭代节奏

- 两周一个 Iteration，默认从周一开始。
- 迭代开始时把承诺项从 Backlog 移到 Todo，并补齐字段。
- 迭代末清理遗留：未完成的 Todo 与 In progress 要么顺延并说明原因，要么退回 Backlog；
  不允许原样留在已结束的迭代里。

## 如何让 issue 进看板

- 使用 Issue Form 创建时，`projects: ["biorchestra/1"]` 会自动加入看板。
- 命令行创建：

  ```sh
  gh issue create --project Biorchestra
  ```

- 已有 issue 补加入：

  ```sh
  gh project item-add 1 --owner biorchestra --url <issue-url>
  ```

- 加入后检查 Status 是否为 Backlog、Priority/Size/Area 是否齐全；缺失项在 `Triage`
  视图里会暴露出来。
