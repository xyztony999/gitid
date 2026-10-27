# PRD — 增量：includeIf 收尾与切换安全（hardening）

| 属性 | 值 |
|------|-----|
| 版本 | v1.0 |
| 日期 | 2026-10-27 |
| 基线 | prd-increment-includeif.md 之上 |
| 模块 | cli（desktop 零代码改动，仅自动受益于 doctor 检查项） |

## 1. 业务目标（G1）

1. 把「错误身份提交」的拦截点前移：切换身份前可预览将写/将清的全部键；CI 与提交前脚本可用审计门禁把污染挡在 push 之前（不引入 git 钩子，ADR-004 不破）。
2. 让 shell 提示符能按需显示生效身份（含 includeIf 来源），「切错而不自知」在每次回车时可见。
3. includeIf 目录绑定（2026-10-11 增量）对外的最后一公里：双语 README 收尾 + ADR-018 决策补录；绑定链路的故障（缺钩子、孤儿片段、目录失效、手改漂移）在 doctor 中可见。

## 2. 功能范围（G2）

### 做什么

| # | 能力 | 命令面 |
|---|------|--------|
| H1 | 文档收尾 + ADR-018 补录 | README / README.zh-CN / docs/design-decisions.md |
| H2 | doctor 绑定健康体检（6 检查项，全只读） | `gitid doctor`（桌面端 doctor 弹窗自动流过） |
| H3 | unbind/remove 回收前片段漂移检测 | `gitid unbind` / `gitid remove` |
| H4 | 切换预览（全作用域） | `gitid use <id> --dry-run [--local\|--repos…]` |
| H5 | 审计门禁退出码 | `gitid audit --expect <id> --strict` |
| H6 | 提示符单行输出 | `gitid current --format prompt` |

### 不做什么

`unset --dry-run`、`bind --dry-run`、桌面端应用前预览 UI（另立增量）、签名体检、scan 并行化、守护进程/git 钩子/自动切换（ADR-002/004/011 恒不破）、凭据能力扩展（ADR-017 不动）。

## 3. 角色（G3）

- 个人开发者：预览切换、体检绑定、提示符集成（不变）。
- 自动化环境（CI / 提交前脚本）：非交互调用 `audit --strict`（读退出码）与 `use --dry-run`（preflight）。无登录态、无偏好。

## 4. 领域对象与关系（G4/G5）

- **DoctorCheck**（既有）：`id` 扩展 6 个新值；`level` 沿用 ok/info/warn/fail。
- **DryRunPreview**：非持久化实体，= 应用活动（applyIdentity）的前置只读视图，复用 changes 清单结构。
- **PromptState**（新枚举）：`id | manual | none`。
- 关系不变：Identity / GitdirBinding / IncludeSnippet 均无结构变更。

## 5. 业务字段（T1 / T9）

- Identity / Store：无字段变更。
- `doctor.checks[]`：新增 `bind-hook`、`bind-snippet-missing`、`bind-snippet-orphan`、`bind-dir-missing`、`bind-nesting`、`bind-snippet-drift`；detail 为可读摘要（涉及身份/路径列表）。
- 命令输入输出（工具类 T9）见 D3 `cli-hardening.md` 契约。

## 6. 查询与导出（T4/T5）

- `current --format prompt`：单行 stdout，供 starship / oh-my-posh / PS1 嵌入。
- doctor 输出与桌面 IPC 结构不变（checks 数组自然变长），无导出格式变更。

## 7. 状态流转（T2）

N/A——无单据状态机。dry-run 不产生状态。

## 8. 业务规则

1. **dry-run 与真跑同算法**：`applyIdentity(…, { dryRun })` 只省略写步骤（cfgSet/cfgUnset/refreshSnippet），before 采集、上一身份 cleanupKeys 计算、changes 推导完全一致——预览所见即真跑所得。
2. **strict 语义**：`--strict` 仅在 `--expect` 给定时生效；`authors.some(polluted)` → exitCode 2。`--strict` 无 `--expect` → 参数错误 exit 1。
3. **prompt 三态**：按 effective (name,email) 匹配档案 → `id`；有配置未匹配 → `manual`；未配置 → `none`。在非 git 目录输出全局匹配结果。恒 exit 0、无颜色。
4. **drift 判定**：期望片段内容 = 以当前档案按 `writeIdentitySnippet` 同参数、同键序在临时文件重建；与磁盘片段逐字节比对。不模拟 git 值转义。
5. **回收策略**：unbind/remove 检出 drift → 打印键级差异摘要与「片段为 gitid 托管生成物」说明 → 默认回收。不新增 `--force`。
6. **doctor 只读**：六项检查不写任何文件、不弹任何交互（ADR 与 doctor 既有哲学一致）。
7. **批量 dry-run preflight**：`--repos` 预览中不存在/非仓库路径如实报错行，存在任一 → exitCode 2（与真跑一致）。
8. **P-03 不变量**：drift 比对与 doctor 检查永不读取、展示 token；期望内容本身不含凭据。

## 9. 异常（N2）

| 场景 | 处置 |
|------|------|
| 片段重建临时文件写失败 | drift 检查降级为 info「无法比对」，不阻塞 unbind/doctor |
| includes.gitconfig 缺失且有绑定 | bind-hook=fail（doctor）；bind/refresh 正常路径会重建 |
| `--strict` 无 `--expect` | exit 1，文案提示门禁需期望身份 |
| prompt 在空档案库 | 正常输出 manual/none，不报错 |

## 10. 非功能（N1）

- 零依赖不变（ADR-001）；全部逻辑进 core.js（ADR-009），desktop 测试逐字节比对照常。
- doctor 新增检查为本地文件与 git 只读探测，无性能敏感面（每身份一次临时文件重建，交互命令可接受）。
- 沙箱 e2e 全覆盖（ADR-006），不触碰真实 `~/.gitconfig`。

## 11. 领域建模结果（D2-2）

### 领域对象清单

| 对象 | 类型 | 变更 |
|------|------|------|
| DoctorCheck | 值对象 | id 枚举扩展 |
| DryRunPreview | 只读视图（changes 复用） | 新增（无持久化） |
| PromptState | 枚举 | 新增 |

### 子流程 I/O 契约

| 子流程 | 输入 | 输出 |
|--------|------|------|
| 切换预览 | identity + scope(s) | changes 清单（不落盘） |
| 审计门禁 | repo + expectId + strict | authors + exitCode |
| 提示符查询 | cwd | 单行 PromptState/id |
| 绑定体检 | store + 托管文件 | checks[]（6 新项） |
| 回收检测 | identity + 磁盘片段 | drift 摘要 + 回收动作 |

### 关联领域对象

Identity（gitdirs）、GitdirBinding、IncludeSnippet、GlobalGitconfig（include 钩子）。

### 过程数据分类

全部为本地只读或既有写路径的守卫；无新增持久化数据。

## 12. PRD 完备性检查

| 检查 | 结果 |
|------|------|
| G1 业务目标 | 通过 |
| G2 功能范围 | 通过（含不做什么） |
| G3 角色 | 通过（新增非交互自动化角色） |
| G4 领域对象 | 通过 |
| G5 对象关系 | 通过 |
| T1/T9 字段与命令 IO | 通过（详见 D3） |
| T2 状态流转 | N/A |
| N1/N2/N3 | 已填 |

## 更新记录

| 版本 | 日期 | 说明 |
|------|------|------|
| v1.0 | 2026-10-27 | initial：H1~H6 六能力范围与规则 |
