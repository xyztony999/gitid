# Gate 1 验证报告 — 设计→代码门控

**模块**：cli（desktop 零代码改动，doctor 检查项自动流过）
**检查时间**：2026-10-27
**设计文档版本**：D0 hardening v1.0；PRD hardening v1.0；CLI 契约 cli-hardening v1.0
**总体判定**：**WARN**

> 未进入 B1。**等待用户确认后才能改 `cli/lib/core.js` 或写业务代码。**
> 本产品为 CLI+桌面工具，HTTP/DDL/工作流类清单标 N/A，按 cli-specs 验收。

## 逐项检查（设计 skill G1-01~G1-08）

| # | 检查项 | 结果 | 说明 |
|---|--------|------|------|
| G1-01 | 三文档全局检查 | ✅ | PRD 能力 H1~H6 ↔ D0 §4 边界 ↔ CLI 契约逐命令对齐；BA/AA/FL 形式化文档无需改动（无新实体/活动，属既有活动增强）——本轮未改 00-architecture，判定可接受 |
| G1-02 | PRD 完备性 | ✅ | G1–G5、T1/T9 通过；T2 N/A（无状态机）；N1–N3 已填 |
| G1-03 | 领域模型分离 | ✅ | 无新聚合根；DryRunPreview 为只读视图；DoctorCheck 枚举扩展；无 Store 结构变更 |
| G1-04 | API 全局检查 | ✅ | CLI 按命令契约；无新 IPC；HTTP/DDL 等 CH* 项 N/A |
| G1-05 | API 变更摘要 | ✅ | cli-hardening.md §6 |
| G1-06 | PageSpec 输出校验 | ✅ | 桌面端零改动（doctor checks 通用渲染 + 既有 i18n level 键），无 D4 交付物 |
| G1-07 | 跨阶段一致性 | ✅ | dry-run 与真跑同算法（PRD 规则 1 ↔ 契约 use 节）；P-02/P-03 不变量；ADR-002/003/004/011/016/017 无一触碰 |
| G1-08 | 枚举池无冲突 | ✅ | doctorCheckId 新 6 值、promptState 新枚举，与 configSource/scanStatus/gpgFormat/locale 无交集 |

## PRD 就绪

| 层级 | 通过/总数 | 状态 |
|------|----------|------|
| 第一层（G1-G5） | 5/5 | PASS |
| 第二层（适用 T1/T9） | 2/2 | PASS |
| 第三层（N1-N3） | 已填 | INFO |

## API 文档完整性（栈适配）

| 章节 | 状态 | 说明 |
|------|------|------|
| CLI 命令契约 | PASS | use/audit/current/doctor/unbind/completion 变更 |
| IPC 契约 | N/A | 无新 IPC |
| HTTP/混合模式/DDL/MQ | N/A | 非本栈 |

## 前后端契约一致性

| 编号 | 检查项 | 状态 |
|------|--------|------|
| CT-001 | doctor 新检查项经既有 checks 数组流过桌面端 | PASS |
| CT-002 | promptState / doctorCheckId 枚举仅 CLI 侧消费 | PASS |

## 建议项（WARN，不阻塞代码，但请先确认）

| # | 问题描述 | 建议 / 请确认 |
|---|---------|---------------|
| 1 | `audit --strict` 采用 **opt-in** | 不改变现有默认退出码（存量脚本零影响）；CI 显式加 `--strict`。备选：默认即门禁（破坏性） |
| 2 | unbind/remove 检出片段手改时**默认回收 + 警告** | 片段是 gitid 托管生成物（2026-10-11 Gate 1 WARN#2 既定）；不加 `--force`。备选：手改时拒绝回收 |
| 3 | 批量 `use --dry-run` 的 exitCode **与真跑一致**（含将失败路径 → 2） | 作为 CI/脚本 preflight 语义。备选：预览恒 0 |
| 4 | `--format prompt` 三态文案 `id` / `manual` / `none` | 单行无色无图标，着色留给用户 shell。备选：带默认图标（⚡/⚠/✗） |
| 5 | 桌面端「应用前预览」**不纳入**本增量 | 需新 IPC + 弹窗 + i18n，另立增量；本增量桌面零代码改动 |
| 6 | 补录 **ADR-018**（includeIf 决策） | 把 2026-10-11 增量的既成决策正式入 ADR 表（正文不写规则、单钩子、立即物化、回收、resolve/realpath 双条件、同路径单绑、嵌套长度升序） |

## 不通过项

无 CRITICAL 失败。

## 判定说明

**WARN**：6 项建议需用户确认（可整包接受或逐条改）。确认后父 agent 可启动 cli 实现（B1：core.js → cli → 沙箱 e2e → sync-core）。确认前不得改 `cli/lib/core.js`。
