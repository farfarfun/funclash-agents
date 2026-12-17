# funclash-agents

面向 AI Agent（Antigravity / Codex / Claude Code 等）的 [funclash](https://github.com/farfarfun/funclash) 生态 `.agents` 配置、参考文档与多 Skill 仓库。仓库根目录直接对应项目的 `.agents/` 目录布局，既作为 [funclash-dev](https://github.com/farfarfun/funclash-dev) 的 Git 子模块使用，也可直接 `git clone` 为目标项目的 `.agents` 目录开箱即用。

## FunClash 2.x

项目结构、模块入口和构建以 [funclash-dev](https://github.com/farfarfun/funclash-dev) 的固定子模块和 [产品构建说明](https://github.com/farfarfun/funclash-dev/blob/master/docs/funroute-private.md) 为准。

| 范围 | 当前入口 |
| --- | --- |
| 客户端 | Mac、Android 与 Web 共用 `apps/funclash-client/lib/main.dart` 和 `lib/remote/device.dart`。Actions 从 `lib/l10n/arb/` 读取四种语言的文案，运行 `dart run intl_utils:generate` 和 `dart run build_runner build`。 |
| 服务与平台 | `apps/funclash-api` 管理协议、持久化和 Android VPN。桌面子进程由客户端的 `core/desktop` 管理，`apps/funclash-cli` 提供入口和 HTTPS。 |
| 验证 | 主工作区 `build.yaml` 在 Actions 运行 Flutter 依赖锁检查、生成、分析、测试和 Web 构建。私有产品任务验证 Rust 和服务协议，公开工作流只组装通过摘要校验的二进制。 |
| 发布 | `apps/funclash/products.py` 定义产品类型、文件名和下载表，正式下载仅在 [funclash](https://github.com/farfarfun/funclash/releases/latest)。 |

## Skills

| Skill | 适用场景 | 入口 |
| --- | --- | --- |
| `core-platform` | FunClash Core 集成、进程生命周期与所有权、FunRoute 事件投递、Android 服务、桌面 IPC、系统代理、托盘、VPN/TUN 与 Windows/Linux Helper | [skills/core-platform/SKILL.md](skills/core-platform/SKILL.md) |
| `localization` | UI 文本修改、硬编码中文扫描、ARB 多语言更新与生成文件校验 | [skills/localization/SKILL.md](skills/localization/SKILL.md) |
| `pre-commit-quality-review` | 提交/整理代码前的结构化质量审查与关键回归决策 | [skills/pre-commit-quality-review/SKILL.md](skills/pre-commit-quality-review/SKILL.md) |
| `ui-work` | Flutter UI、Widget、Material You 样式、超椭圆圆角规范、导航表面与异步反馈交互 | [skills/ui-work/SKILL.md](skills/ui-work/SKILL.md) |

## 参考文档

| 文件 | 说明 |
| --- | --- |
| [project.md](project.md) | 项目概览、Flutter/Dart 版本约束、Fork 依赖与构建环境 |
| [commands.md](commands.md) | 构建、开发、代码生成与测试命令 |
| [rules.md](rules.md) | Lint、测试、生成代码、注释密度与提交规范 |
| [architecture.md](architecture.md) | Core 集成、Provider、数据库、Manager、构建系统与本地插件架构 |
| [setting-changes.md](setting-changes.md) | 配置项变更生效机制（热更新 / 重载配置 / 重启 Android VPN） |
| [agent-config.md](agent-config.md) | `AGENTS.md`、`.agents`、Skills 与 Hooks 的分工原则 |
| [skills.md](skills.md) | 仓库内 Skills 索引与编写规范 |
| [worktrees.md](worktrees.md) | Claude Code / Codex / Gemini 的 Git worktree 清理规范 |
| [flutter-upgrade.md](flutter-upgrade.md) | 升级 Flutter SDK 前需复核的版本绑定 workaround |

## 安装与使用

### 方式一：通过 `funclash-dev` 子模块（推荐）

```bash
git clone --recurse-submodules https://github.com/farfarfun/funclash-dev.git
```

### 方式二：直接克隆为项目的 `.agents` 目录

```bash
git clone https://github.com/farfarfun/funclash-agents.git .agents
```

### 方式三：使用 `skills` CLI

```bash
npx skills add farfarfun/funclash-agents
```

---

## 关于 farfarfun

[farfarfun](https://github.com/farfarfun) 是一个专注于实用工具库的开源组织，
涵盖云存储、数据处理、AI、多媒体与开发工具链等方向。

- 🏠 组织主页：<https://github.com/farfarfun>
- 📧 联系：farfarfun@qq.com

本项目基于 [MIT](LICENSE) 协议开源。
