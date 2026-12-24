# gitid — Git 多身份管理器

[English](./README.md)

管理多套 git 身份（`user.name` / `user.email` / `user.signingkey` / `commit.gpgsign` / `gpg.format` / 自定义键），一键应用于**全局**或**单个仓库本地**配置——避免"用公司邮箱提交了个人仓库"。**CLI + 桌面端（Electron）双形态**，共用同一份身份档案。

CLI 零依赖 Node（≥ 18），档案存于 `~/.config/gitid/config.json`，git 配置始终以 git 自身为事实源，无后台钩子。

## 安装

```bash
npm install -g ./cli        # 同时注册 gitid 与 git-id 两个命令（git id 亦可调用）
```

## 快速开始

```bash
gitid import                                   # 把现有全局 git 配置导入为第一个身份
gitid add personal --name tony --email tony@me.dev
gitid add work     --name 张三 --email zhangsan@corp.com --signingkey KEY123 --gpgsign --format ssh

gitid use work                                 # 切换全局身份
gitid use personal --local                     # 仅当前仓库用个人身份（本地覆盖）
gitid use work --dry-run                       # 预览将写入/将清除的键，不落任何配置
gitid bind work --dir ~/work                   # 把身份绑定到目录树：树下新 clone 自动继承（includeIf）
gitid current                                  # 查看当前目录生效身份与来源
gitid current --format prompt                  # 单行 id/manual/none，嵌入 shell 提示符
gitid scan ~/Projects                          # 批量审计各仓库的身份配置
gitid scan ~/Projects --save                   # 把它存为默认扫描目录，此后 gitid scan 直接用
gitid scan ~/Projects --format csv --output report.csv
gitid import --scan ~/Projects                 # 收编扫描结果中的 ⚠ 手配身份
gitid use work --repos ~/a --repos ~/b         # 对多仓写入本地身份（全量覆盖）
gitid audit --expect work                      # 提交作者分布 + mailmap 建议（不写 .mailmap）
gitid audit --expect work --strict             # CI/提交前门禁：存在污染作者退出码 2
gitid doctor                                   # 环境体检（含目录绑定健康；不读 token、不一键修复）
gitid remote mirror https://gitee.com/<user>/<repo>.git  # 当前仓库 git push 同时推 GitHub 与 gitee
```

## 命令一览

| 命令 | 用途 |
|------|------|
| `add <id> --name --email [--signingkey] [--gpgsign] [--format openpgp\|ssh\|x509] [--set k=v]` | 新增/更新身份档案（重复 add 为覆盖更新）。省略 `--format` 则档案不声明 `gpg.format`，应用时会 unset |
| `list` | 列出所有身份（★ 当前全局 ◆ 当前仓库本地覆盖） |
| `use <id> [--local] [--repos <path>…] [--dry-run]` / `local <id>` | 应用身份：默认全局；`--local` 或 `--repos` 对每个仓库本地全量覆盖；`--dry-run` 与真跑同一算法只算不写（批量含将失败路径时退出码 2，可作 preflight） |
| `current [--format prompt]` | 生效身份及每键来源（本地覆盖 → 目录绑定 → 全局回退）；`--format prompt` 输出单行 `id`/`manual`/`none` 供 shell 提示符嵌入 |
| `bind <id> --dir <路径>` | 把身份绑定到目录树：立即物化片段 + includeIf（目录不存在也可绑定），树下仓库（含新 clone）自动继承 |
| `unbind <id> [--dir <路径>]` | 解除目录绑定并回收托管片段；回收前检测片段是否被手改，如实警告 |
| `unset [--local\|--global]` | 清除身份键（默认 --local，含 `gpg.format`） |
| `remove <id>` | 删除身份档案（不影响已写入的 git 配置） |
| `import [--as <id>] [--scan [目录]]` | 导入现有全局 git 身份，或收编扫描中的 ⚠ 手配 |
| `scan [目录] [--depth N] [--save] [--format json\|markdown\|csv]` | 扫描 git 仓库审计身份与远程镜像状态（✓ 正常 / ✗ 缺失 / ⚠ 手配 / ◆ 本地覆盖 / ⊕ 镜像推送）；`--save` 将目录与深度存为默认，桌面端共用 |
| `audit [仓库] [--expect <id>] [--strict]` | 聚合作者分布；对照期望身份标污染；打印 mailmap 建议（**不写** `.mailmap`）；`--strict` 门禁模式存在污染作者时退出码 2 |
| `doctor` | 只读环境体检：git 版本、凭据助手、SSH 与 insteadOf、insteadOf 冲突、目录绑定健康（include 钩子 / 片段缺失与孤儿 / 绑定目录失效 / 嵌套 / 手改漂移） |
| `completion <bash\|zsh\|fish\|pwsh>` | 打印静态补全脚本 |
| `remote [list \| mirror <url> \| unmirror] [--remote <name>]` | 当前仓库远程镜像管理：`mirror` 设多 pushurl 使 `git push` 同时推原始远程与镜像；fetch 与凭据（GCM/SSH）不受影响 |
| `credential [list \| login <host> \| set <host> <user> \| remove <host>]` | 凭据管道：token 经 git credential 协议直达 helper（GCM/钥匙串），gitid 不留存不回显；`login` 推荐（GCM 自身弹窗），`set` 走隐藏输入/管道粘贴 PAT |

身份可携带 `--insteadOf 原始地址=替换地址`（可重复）的 URL 重写（镜像加速 / 多账号 SSH 别名 / 带用户名 HTTPS），随 `use` 一并应用，切换身份自动清理不残留（ADR-016）；`gitid current` 可查看生效的重写。`--account host=用户名`（可重复）为凭据账号选择器：GCM 按用户名取对应凭据，切换身份同样自动清理（ADR-017）。

## 多账号与镜像推送

**HTTPS + GCM 多账号**（token 全程在钥匙串，gitid 不经手）：

```bash
gitid credential login github.com            # 触发 GCM 弹窗登录（推荐）
gitid credential set github.com corp-zhang   # 或粘贴 PAT（隐藏输入；同键再 set 即改密）
gitid add work --name 张三 --email z@corp.com --account github.com=corp-zhang
gitid use work                               # push 自动用 corp-zhang 的凭据
```

**SSH 多账号**（密钥归 `~/.ssh/config` 的 host 别名，gitid 只写重写规则）：

```bash
gitid add work --name 张三 --email z@corp.com \
  --insteadOf git@github.com:=git@github.com-work:   # 配合 ssh config 的 Host github.com-work
```

完整帮助：`gitid help`。

## 目录级身份绑定（includeIf.gitdir）

把身份绑到一棵目录树，树下所有仓库（包括之后新 clone 的）自动继承该身份，不必逐仓写 local：

```bash
gitid bind work --dir ~/work            # 绑定：立即写托管片段与 includeIf 规则
gitid unbind work --dir ~/work          # 解绑并回收片段
```

- 生效优先级由 git 计算：**local > 目录绑定 > global**；`gitid current` / `scan` 用 `--show-origin` 标注来源（▣ 表示来自目录绑定）。
- 规则不进 `~/.gitconfig` 正文：gitid 只在自己的配置目录维护 `includes.gitconfig`（includeIf 规则）与 `snippets/<id>.gitconfig`（身份键），全局仅一条稳定的 include 钩子（ADR-018）。
- 片段是 gitid 托管的生成物：改档案或全局 `use` 会刷新对应片段；`unbind` / `remove` 回收，回收前检测手改并如实警告。
- 同一路径只能绑一个身份；祖先/后代嵌套允许，更深的目录胜出。`gitid doctor` 体检整条链路（钩子/片段/目录/嵌套/漂移）。

## 设计要点

- **档案与配置分离**：展示"当前身份"时用生效 name+email 对档案无状态匹配，永不与 git 实际配置漂移（ADR-002）。无「已应用」标记，无后台自动切换。
- **use 为全量覆盖**：切换到无签名身份时自动清理 `user.signingkey` / `commit.gpgsign` / `gpg.format`，不残留（ADR-003）；extras 与 insteadOf URL 重写、凭据选择器同样切换即清理（ADR-016/017）
- **目录绑定用 git 原生 includeIf**：规则只写托管片段，生效由 git 计算；无守护进程、无 git 钩子（ADR-018）
- **凭据零接触**：gitid 是凭据管道而非仓库——token 经 stdin→git credential 协议直达 helper/钥匙串，不落档案、不日志、不回显；身份只带"选哪个账号"的选择器（ADR-017）
- **原子写入**：档案 tmp+rename 落盘，权限 0600（ADR-007）

更多决策见 [docs/design-decisions.md](./docs/design-decisions.md)，对象模型见 [docs/object-model.md](./docs/object-model.md)，架构见 [docs/architecture.md](./docs/architecture.md)。

## 开发

```bash
cd cli && npm test                 # e2e 39 例，沙箱 HOME 隔离，不触碰真实 ~/.gitconfig
cd desktop && pnpm test            # 核心字节一致 + 沙箱应用
cd desktop && pnpm run build:renderer
```

## 桌面端（Electron + Vue3 + AntD）

与 CLI 共用同一份身份档案（`~/.config/gitid/config.json`），**CLI 的改动实时同步到界面**（档案监听广播），托盘可在不打开主窗口的情况下快速切换全局身份。构建桌面端需要 Node.js 22+ 与 pnpm 12（版本由 `desktop/package.json` 的 `packageManager` 钉住）。

```bash
cd desktop
pnpm install
pnpm start          # 构建渲染层并启动（生产形态）
pnpm run dev        # 开发模式（vite 热更新 + electron）
pnpm run package     # 内网开发机：linux-arm64 AppImage + make-deb 离线装配 deb → desktop/dist/
pnpm run dist:linux  # 联网/CI：linux x64+arm64 的 AppImage/deb/rpm（electron-builder 原生目标）
pnpm run package:win # Windows x64 + arm64 NSIS 安装包 → desktop/dist/
```

配置档案位置：Linux/macOS 为 `~/.config/gitid/config.json`（XDG），Windows 为 `%APPDATA%\gitid\config.json`；`$GITID_CONFIG` 可覆盖。两形态均要求 `git` 在 PATH 上（桌面端只调用 git 自身，不内置）。

| 功能 | 说明 |
|------|------|
| 身份管理 | 新增/编辑/删除身份（含 insteadOf URL 重写、凭据账号选择器与可选 `gpg.format`），一键切换全局身份（含签名键/重写/选择器自动清理，与 `gitid use` 同语义） |
| 仓库审计 | 扫描任意目录下的 git 仓库，可视化各仓库生效身份/缺失/手配状态与远程镜像（⊕）/凭据账号（@user）；每个仓库通过下拉独立选择「继承全局」或单独设置本地身份，选即生效；可一键开启/取消镜像推送。多选后可收编手配、批量应用（默认可「仅缺失」）、导出 json/markdown/csv。行内「历史」打开作者抽屉与 mailmap 只读建议（不写 `.mailmap`、不 rewrite） |
| 凭据 | 登录（触发 GCM 自身弹窗，token 不经 gitid）、凭据账号总览（选择器+登录线索 → helper 实存探测）、粘贴 PAT 保存/覆盖、删除；token 仅内存中转直达 helper，不落档案不回显。凭据 Tab 布局不变，体检入口在页头 |
| 页头 | 语言 zh/en（写入 `settings.locale`）、环境体检 Modal（重新检测/关闭，无一键修复、不展示 token）、GitHub Releases 更新横幅。深色模式仍跟随系统 |
| 托盘快速切换 | 系统托盘列出全部身份，单击即切换全局身份；关闭主窗口后托盘常驻 |

架构：主进程 `desktop/main/`（窗口/托盘/IPC/档案监听）+ 渲染层 `desktop/renderer/`（Vue3 + AntD 4），业务核心直接复用 `cli/lib/core.js`（打包时经 `scripts/sync-core.mjs` 同步，一致性有测试保障）。自动更新走 electron-updater + GitHub Releases，**不进 core**；开发/解压目录/无网络时返回「无更新」，不抛产品故障。

## 发版流水线

打版本 tag 并推送到两端即触发：

```bash
git tag v0.1.0 && git push github v0.1.0 && git push origin v0.1.0
```

- **GitHub Actions**（`.github/workflows/release.yml`）：沙箱测试（CLI e2e + 桌面端含 xvfb 全链路）→ 构建 **linux x64/arm64 × AppImage/deb/rpm**（6 个产物）与 **win x64/arm64 双架构合一 NSIS** → 自动创建 GitHub Release 并附产物（含 `latest*.yml` 供自动更新）。
- **gitee 侧**：仅接收代码与 tag 推送（不做 Release 镜像，正式产物以 GitHub Release 为准）；Gitee Go 原生流水线（`.workflow/release.yml`，需在仓库设置开通）做同源构建验证。
- **日常 CI**（`.github/workflows/ci.yml`）：push/PR 在 ubuntu/windows 双平台跑沙箱测试。

## 仓库结构

| 内容 | 位置 |
|------|------|
| CLI 实现 | `cli/`（bin/ 入口 + lib/ 共用核心 + test/） |
| 桌面端实现 | `desktop/`（main/ 主进程 + renderer/ Vue3 渲染层 + scripts/） |
| 设计文档 | `docs/`（设计决策 ADR-001~018 / 对象模型 / 架构） |
| CI/CD | `.github/workflows/`（Actions 发版/日常测试）+ `.workflow/`（Gitee Go） |

## License

[MIT](./LICENSE) © Xinyi Zhang
