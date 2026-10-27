# gitid CLI 命令契约（增量：includeIf 收尾与切换安全）

| 属性 | 值 |
|------|-----|
| 版本 | v1.0 |
| 状态 | 草稿 |
| 最后更新 | 2026-10-27 |
| 模块 | cli |
| 功能类型 | 工具类 |
| 对照规格 | profiles/node-cli/skills/cli-specs/SKILL.md |

退出码通例：0=成功；1=用户/参数错误；2=git/IO 错误。

托管文件与 IDENTITY_KEYS 沿用 `cli-includeif.md`；本增量无 Store 结构变更、无新 IPC（desktop doctor 检查项经既有 `runDoctor` checks 数组自动流过）。

---

## use / local（变更）

- 用途：既有全量覆盖写入，新增**预览**
- 选项：| --flag | 取值 | 默认 | 说明 |
  | --dry-run | 布尔 | false | 只计算并展示将写入/将清除的键，不执行任何写 |
- 行为：
  - 与真跑同一算法：before 采集、上一身份 cleanupKeys（extra/insteadOf 残留清理）计算、changes 推导一致；省略全部 cfgSet/cfgUnset
  - 全作用域一致：全局、`--local`、`--repos` / `--repos-from` 批量
  - 全局预览且身份有 gitdirs 时，提示行 `将刷新 snippet <id>`（不写）
- 输出：标题含「预览（未写入）」+ 既有变更清单渲染；批量逐仓一行
- 退出码：0；批量预览存在将失败路径（不存在/非仓库）→ 2（preflight 语义）；参数错误 → 1
- 副作用：**无**（不写 git config、不写 store、不刷新 snippet/includes）

---

## audit（变更）

- 用途：既有作者聚合与 mailmap 建议，新增**门禁退出码**
- 选项：| --flag | 取值 | 默认 | 说明 |
  | --strict | 布尔 | false | 门禁模式：存在污染作者时以非零码退出 |
- 行为：`--strict` 且 `--expect <id>` 给定 → `authors.some(a => a.polluted)` 时 `process.exitCode = 2`；干净 → 0。`--strict` 无 `--expect` → 参数错误 exit 1（文案：门禁需要期望身份）
- 输出：人读表格 / `--json` 结构均不变（已含 `polluted` 字段）
- 副作用：无（仍不写 `.mailmap`）
- CI 用例：`gitid audit --expect work --strict || exit 1`

---

## current（变更）

- 用途：既有生效身份展示，新增**提示符单行输出**
- 选项：| --flag | 取值 | 默认 | 说明 |
  | --format | `prompt` | 既有默认（人读多行） | 单行无色输出 |
- 行为（`--format prompt`）：
  | 生效状态（effective name+email 匹配档案） | 输出 |
  | 匹配 | `id`（档案 id 原样） |
  | 有 user.name / user.email 但未匹配 | `manual` |
  | 未配置 | `none` |
  - 单行、无 ANSI 色、无图标；着色/前缀留给用户 shell。非 git 目录按全局匹配输出
- 退出码：恒 0（展示命令）
- 副作用：无

---

## doctor（变更）

- 用途：既有只读环境检查，新增**绑定健康体检**
- 新检查项（`checks[]` 追加；全部只读）：
  | id | level | 条件 | detail 摘要 |
  |----|-------|------|------------|
  | bind-hook | fail | 存在 gitdirs 绑定但全局 `include.path` 缺 gitid includes 钩子（绑定静默失效） | 缺失的钩子路径 |
  | bind-hook | info | 无绑定但钩子仍在 | 无害残留 |
  | bind-snippet-missing | fail | 身份有 gitdirs 但 `snippets/<id>.gitconfig` 不存在 | 身份列表 |
  | bind-snippet-orphan | warn | 片段无主（身份已删或无 gitdirs） | 孤儿片段文件列表 |
  | bind-dir-missing | warn | gitdir 目录在磁盘不存在 | 绑定路径列表 |
  | bind-nesting | info | 跨身份祖先/后代目录重叠 | 重叠对；声明「更具体（更深）目录胜出」 |
  | bind-snippet-drift | warn | 片段内容 ≠ 按档案重算的期望内容 | 身份列表 |
- 行为：无绑定时输出单条 ok（「无目录绑定」）；drift 比对用临时文件重建逐字节比对，重建失败降级 info「无法比对」
- 退出码：既有规则不变（存在 fail → 2）
- 副作用：无

---

## unbind / remove（变更）

- 用途：既有解绑/删除回收片段，新增**回收前漂移检测**
- 行为：将删除 `snippets/<id>.gitconfig` 前，若磁盘内容 ≠ 按档案重算期望 → 先打印键级差异摘要与「片段为 gitid 托管生成物，回收将丢弃手改」说明，随后**默认继续回收**（不新增 --force）
- 输出：变更清单前多一段 drift 警告
- 退出码/其余契约：不变

---

## completion（变更）

- `use` / `local` 补 `--dry-run`；`audit` 补 `--strict`；`current` 的 `--format` 值集补 `prompt`

---

## add / list / scan / import / unset / bind / remote / credential

- 无契约变更（bind 本身不加 --dry-run：无破坏面）

---

## 枚举

| 枚举 | 值 | 来源 |
|------|----|------|
| doctorCheckId | 既有 + `bind-health` `bind-hook` `bind-snippet-missing` `bind-snippet-orphan` `bind-dir-missing` `bind-nesting` `bind-snippet-drift` | 本增量（`bind-health` 为 v1.1 增补） |
| promptState | `id`, `manual`, `none` | 本增量 |

---

## 错误码（CLI 文案）

| 场景 | 退出 | 文案要点 |
|------|------|----------|
| `--strict` 无 `--expect` | 1 | 门禁需要期望身份（--expect） |
| dry-run 批量含无效路径 | 2 | 沿用既有批量错误行，exitCode 与真跑一致 |
| drift 临时重建失败 | 0（降级） | doctor/unbind 以 info/warn 提示无法比对，不阻塞 |

---

## 6. 更新记录

| 版本 | 日期 | 变更类型 | 说明 |
|------|------|----------|------|
| v1.0 | 2026-10-27 | initial / interface_added | use/audit/current/doctor/unbind/completion 变更；doctorCheckId、promptState 枚举 |
| v1.1 | 2026-10-27 | interface_changed | 实现期确认三点：① 无任何绑定痕迹时 doctor 以单条 `bind-health` ok 收敛（避免六行空转）；② 桌面端实际改动仅为 i18n 词条 `app.check.bind-*`（检查项标签经 `t('app.check.<id>')` 渲染），`level:info` 由桌面 `loadDoctor` 归并为 ok 显示、CLI 以青色渲染，无 UI/IPC 改动；③ 修复既有边界：`use --repos <不存在路径>` 原先因 spawnSync cwd ENOENT 误报「未找到 git 命令」整体退出 1，现按行报「不是 git 仓库」+ 退出码 2（真跑与 dry-run 同语义） |
