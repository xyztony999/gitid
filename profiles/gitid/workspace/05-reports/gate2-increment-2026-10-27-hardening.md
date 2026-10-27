# Gate 2 验证报告 — 实现→交付门控

**模块**：cli（desktop 仅 i18n 词条）
**检查时间**：2026-10-27
**对照设计**：D0 hardening v1.0 / PRD hardening v1.0 / cli-hardening v1.1
**总体判定**：**PASS**（CRITICAL 全过；1 项既有边界 bug 实现期发现并修复，已记入契约 v1.1）

## 交付物清单

| 能力 | 实现 | 测试 |
|------|------|------|
| H1 文档收尾 | README / README.zh-CN 补 bind/unbind、--dry-run、--strict、--format prompt、目录绑定专节；ADR-018 补录入 docs/design-decisions.md | 文档（人审） |
| H2 doctor 绑定体检 | core `bindingHealthChecks`：bind-hook / bind-snippet-missing / bind-snippet-orphan / bind-dir-missing / bind-nesting / bind-snippet-drift；无绑定痕迹收敛为单条 `bind-health` ok | e2e「doctor 绑定体检」六情形逐一断言 + 既有结构用例更新 |
| H3 回收漂移检测 | core `checkSnippetDrift`（同键序临时文件重建逐字节比对 + 键级差异）；unbind/remove 结果携带 drift，CLI 如实警告后默认回收 | e2e「unbind/remove 回收前检测片段手改」 |
| H4 use --dry-run | core `applyIdentity(…, { dryRun })` 同算法只算不写（含 cleanupKeys）；批量 `applyIdentityLocalBatch` 同参；CLI 全作用域接线 + 「将刷新 snippet」预览行 | e2e「use --dry-run」：全局/本地/批量/绑定提示，逐键断言零写入 |
| H5 audit --strict | CLI 门禁：污染 → exit 2；opt-in；`--strict` 无 `--expect` → exit 1；--json 结构不变 | e2e「audit --strict」：干净 0 / 污染 2 / json 2 / 缺 expect 1 / 默认不门禁 0 |
| H6 current --format prompt | 快路径（仅 effective name/email + 匹配，跳过来源与凭据探测）；三态 id/manual/none；非法值 exit 1 | e2e「current --format prompt」四态断言 |
| completion | 四 shell 补 use/local --dry-run、audit --strict、current --format（值表含 prompt） | completion 结构用例沿用 |
| desktop | i18n `app.check.bind-*` zh/en 七词条；无 IPC/UI 逻辑改动（loadDoctor 将 info 归并 ok 渲染） | desktop 8 绿 1 skip（既有 xvfb skip）+ build:renderer 绿 |

## 测试证据

```
cli:     39/39 pass（原 34 + 新 5；doctor 结构用例更新 bind-health）
desktop: 8 pass / 1 skip（无 xvfb，既有预期）+ core 字节一致 + build:renderer ✓
```

## 硬性纪律核查（CRITICAL）

| 编号 | 检查项 | 结果 |
|------|--------|------|
| EC-01 | 业务逻辑只进 `cli/lib/core.js`，CLI 仅交互展示 | ✅ dry-run/strict/prompt/体检逻辑全在 core 或纯展示层 |
| EC-02 | 改 core 后 `npm run sync-core` | ✅ 66581 字节同步，desktop 测试逐字节比对通过 |
| EC-03 | 沙箱隔离，不触真实 `~/.gitconfig` / `~/.config/gitid` | ✅ 新用例全部经 makeSandbox（独立 HOME + GITID_CONFIG） |
| EC-04 | use 全量覆盖语义不变（ADR-003/016/017） | ✅ dry-run 复用同一 applyIdentity 路径，真跑行为零改动 |
| EC-05 | 无守护进程 / git 钩子 / 已应用标记（ADR-002/004/011） | ✅ 全部能力为按需调用或只读探测 |
| EC-06 | 凭据零接触（ADR-017）：token 不落档案/日志/IPC | ✅ 新代码不触凭据路径；doctor 输出零 token（既有用例断言延续） |

## 实现期偏差（已按流程记入契约 v1.1）

1. `bind-health` 收敛行：无任何绑定痕迹时六项检查以单条 ok 呈现，避免空转六行。
2. 桌面改动量修正：检查项标签经 `t('app.check.<id>')` 渲染，需 i18n 词条（原判定"零代码改动"不成立，实际为 i18n-only）；`level:info` 桌面归并 ok、CLI 青色渲染。
3. **既有边界 bug 修复**：`use --repos <不存在路径>` 原先因 spawnSync cwd ENOENT 被误报「未找到 git 命令」整体退出 1；现短路为按行「不是 git 仓库」+ 退出码 2（真跑与 dry-run 同语义）。由新增 dry-run 批量用例暴露。

## 遗留与后续（不阻塞本增量）

- unset --dry-run（对称补齐）、桌面端应用前预览 UI：另立增量
- 签名体检（doctor 探测 signingkey 可解析性）、scan 并行化：产品讨论 backlog
- Electron 真机点验 doctor 新行显示：随下轮桌面冒烟
