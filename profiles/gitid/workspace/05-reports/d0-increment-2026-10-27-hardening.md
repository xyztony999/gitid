# D0 需求澄清报告 — 增量「includeIf 收尾与切换安全（hardening）」

| 属性 | 值 |
|------|-----|
| 日期 | 2026-10-27 |
| 启动模式 | 增量 |
| 需求类型 | 增强（收尾 + 安全加固；入口=BA「身份切换」「审计与体检」两活动增强） |
| 澄清状态 | 已完成（决定点均可从会话决策 + 现有 ADR/不变量推出；6 项方案默认留 Gate 1 确认） |

## 1. 启动模式判定

| 项 | 结论 |
|----|------|
| 模式 | **增量** |
| 依据 | INDEX 中 `gitid-bootstrap` / `gitid-desktop` / `gitid-increment-includeif` 均 complete，无断点。本轮来自 2026-10-27 产品功能讨论的会话决策：「短期做一 + 二——includeIf 收尾、切换安全与 CI 拦截」 |
| 变更入口 | BA：身份切换活动增加「预览」前置；审计与体检活动增加「绑定健康检查」「CI 门禁」「提示符集成」 |

**不在本增量**（讨论中已明确延后）：签名体检（doctor 探测 signingkey 可解析性）、scan 并行化、macOS 桌面分发、桌面端应用前预览 UI（见 §4.9）。

## 2. 业务概念提取

| 维度 | 提取结果 |
|------|----------|
| 业务术语 | 预览（dry-run）、污染门禁（strict）、提示符输出（prompt）、绑定健康体检、孤儿片段、片段漂移（drift）、嵌套绑定 |
| 业务流程 | 切换前预览变更 → 确认写入；CI/提交前按期望身份门禁审计；shell 提示符按需查询生效身份；doctor 体检 includeIf 绑定链路健康 |
| 业务角色 | 个人开发者（不变）；新增**自动化环境**（CI / 提交前脚本）作为 `audit --strict` 的非交互调用方 |
| 业务规则 | 见 §4；不得违反 P-01~P-06 与 ADR-002/003/004/011/016/017 |
| 业务数据 | `doctor.checks` 增 6 类检查项；`promptState` 新枚举；**无 Store 结构变更**（gitdirs/身份字段均不动） |

## 3. 与现有架构匹配

| 概念 | 匹配 | 对应项 | 后续 |
|------|------|--------|------|
| `use` 变更清单（事后展示） | 完全匹配 | `applyIdentity` 的 before/cleanupKeys/changes（ADR-016） | 增 dryRun 路径：同一算法只算不写 |
| `audit` polluted 字段 | 完全匹配 | `auditRepo().authors[].polluted` | CLI 增 `--strict` → 退出码映射 |
| `current` 生效身份匹配 | 完全匹配 | `matchIdentity` + `cfgGetOrigin` | 增 `--format prompt` 单行无色输出 |
| doctor checks 通用结构 | 完全匹配 | `runDoctor` 返回 `{id,level,message,detail}`；桌面端通用表格渲染 | 增绑定健康检查项（桌面零代码自动流过） |
| 托管片段生命周期 | 部分匹配 | bind/unbind/remove + `snippets/<id>.gitconfig` | unbind/remove 回收前漂移检测 |
| includeIf 决策记录 | **缺失** | `docs/design-decisions.md` 止于 ADR-017；README 无 bind/unbind | 补录 ADR-018 + 双语 README 收尾 |
| 桌面「应用前预览」 | 无现成 UI | —（需新 IPC + 弹窗 + i18n） | 不纳入本增量，另立 |

**需求类型判定**：整体为**增强**。无新业务域；L1 仍「Git 多身份管理」；无 Store 结构变更、无新 IPC、无新守护进程类设施。

## 4. 已确认的边界与默认（⛳ 六项进 Gate 1 确认）

1. **H1 文档收尾**：README.md / README.zh-CN.md 补 `bind` / `unbind`（Quick start + Commands 表 + 目录绑定说明段）；`docs/design-decisions.md` 补 **ADR-018**（includeIf 决策补录：规则不进 `~/.gitconfig` 正文、单 include 钩子、bind 立即物化、unbind/remove 回收、路径 resolve/realpath 双条件、win32 `gitdir/i`、同路径单绑、嵌套按路径长度升序=更深者后写胜出）。
2. **H2 doctor 绑定健康体检**，6 个新检查项，全部**只读**：
   | 检查项 | 条件 | level |
   |--------|------|-------|
   | `bind-hook` | 存在 gitdirs 绑定但全局 `include.path` 缺钩子（绑定静默失效） | **fail**；反向（无绑定但钩子在）= info 无害残留 |
   | `bind-snippet-missing` | 身份有 gitdirs 但 `snippets/<id>.gitconfig` 不存在（includeIf 命中空文件） | **fail** |
   | `bind-snippet-orphan` | `snippets/` 下片段无主（身份已删/无 gitdirs） | warn |
   | `bind-dir-missing` | gitdir 目录在磁盘不存在（外接盘未挂载/目录被移走） | warn（不可 fail） |
   | `bind-nesting` | 跨身份祖先/后代目录重叠 | info，声明「更具体（更深）目录胜出」 |
   | `bind-snippet-drift` | 片段内容 ≠ 按档案重算的期望内容（被手改） | warn |
3. **H3 unbind/remove 回收前漂移检测**：⛳ 检测到片段被手改 → 如实展示将被丢弃的差异摘要（键级），**默认仍回收**（片段是 gitid 托管生成物，gate 2026-10-11 WARN#2 既定），不新增 `--force`。
4. **H4 `use --dry-run`**（`--local` / `--repos` / `--repos-from` 全作用域一致）：复用变更清单渲染，标题明示「预览（未写入）」；不写 git config、不刷新 snippet（预览提示「将刷新 snippet \<id\>」行）；cleanupKeys（上一身份残留清理）在预览中如实列出。⛳ 批量预览 exitCode 与真跑一致（存在将失败路径 → 2，作为 preflight 语义）。
5. **H5 `audit --strict`**：⛳ **opt-in**，不改变现有默认退出码。`--expect` 下存在 `polluted=true` 作者 → exit 2；干净 → 0；`--strict` 无 `--expect` → exit 1（参数错误）。`--json` 输出结构不变（已含 polluted）。
6. **H6 `current --format prompt`**：单行、无 ANSI 色、无表格。⛳ 三态文案：匹配档案 → `id`；有 user.name/email 未匹配 → `manual`；未配置 → `none`。着色与图标留给用户 shell。退出码恒 0。
7. **实现约束**：全部业务逻辑进 `cli/lib/core.js`（改完 `npm run sync-core`）；漂移比对采用「同参数临时文件重建后逐字节比对」，不模拟 git 值转义；completion 四 shell 补 `use/local --dry-run`、`audit --strict`、`current --format prompt`。
8. **测试**：沙箱 e2e 覆盖 H2 六情形、H3 漂移回收警告、H4 全作用域零写入断言（dry-run 后逐键比对 git config 不变）、H5 三态退出码、H6 三态输出；desktop 跑既有测试回归（零代码改动）。
9. **明确不做**：`unset --dry-run`（对称补齐留下轮）、`bind --dry-run`（无破坏面）、桌面端应用前预览 UI（另立增量，本增量 CLI 先行）、签名体检、scan 并行化、任何守护进程/git 钩子（ADR-002/004/011）。

## 5. D0 完成判定

- [x] 全部业务概念已匹配或标注新增
- [x] 新增概念业务边界已确认（6 项默认方案已列明待确认）
- [x] 用户类型已明确（个人开发者 + 自动化环境非交互调用方）
- [x] 核心实体与关系已识别（无新实体；DoctorCheck/枚举扩展）
- [x] 无新单据状态机；dry-run 是应用活动的前置只读视图，strict 是审计活动的退出码映射
- [x] 关键业务规则已确认（含产品不变量 P-01~P-06 与 ADR 约束）
- [x] 集成关系已明确（仍仅 git include/includeIf 与 git 自身命令；无新外部集成）
