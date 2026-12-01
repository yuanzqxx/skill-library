# skill-library

储存用于 codex 的科研技能。

技能库工作区：集中存放从各上游仓库拉取的 agent skills，并管理它们在本地工作区中的安装。

## 目录结构

| 路径 | 说明 | 版本管理 |
|---|---|---|
| `nature-skills/` | [Nature Skills](https://github.com/Yuan1z0825/nature-skills)：24 个科研写作技能 | 独立 git 仓库，已 gitignore |
| `research-paper-writing/` | [Research-Paper-Writing-Skills](https://github.com/Master-cai/Research-Paper-Writing-Skills) | 独立 git 仓库，已 gitignore |
| `scientific-agent-skills/` | [scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills)：172 个科学技能 | 独立 git 仓库，已 gitignore |
| `.agents/skills/` | 本工作区装载的技能（DSH 项目级技能根） | 本仓库管理（当前被 gitignore） |

三个上游仓库是**各自独立的 git 仓库**，不是本仓库的子模块，请分别在它们的目录内执行 `git pull`。

## 本机 git 环境要点

- git：`2.56.0.windows.4`
- **认证走 HTTPS**：三个上游仓库的 `origin` 均为 `https://github.com/...`，
  凭据由 `credential.helper=manager`（Windows 凭据管理器）提供，拉取不会弹窗。
- 全局配置**不含** `url.*.insteadOf` 改写规则，HTTPS 地址保持原样。
  （历史上曾配置 `url.git@github.com:.insteadof https://github.com/` 把 HTTPS 改写成 SSH，
  2026-12-01 已移除，备份见 `~/.gitconfig.bak-*`。）
- **本仓库对象格式为 SHA-256**：Git 不允许 SHA-1 客户端与 SHA-256 远端互通
  （`fatal: mismatched algorithms`）。本仓库与该 GitHub 远端都是 SHA-256，保持一致。

## 技能装载到工作区

DSH 扫描技能根的顺序（优先级由高到低）：

| 优先级 | 路径 |
|---|---|
| 100 | `<项目根>/.dsh/skills` |
| 200 | `<项目根>/.agents/skills` |
| 400 | `~/.dsh/skills` |
| 500 | `~/.agents/skills` |

**只认一层深度**：必须是 `<技能根>/<技能名>/SKILL.md`，嵌套的 `**/SKILL.md` 不会被发现。
`<项目根>` 指最近的含 `.git` 的祖先目录。

把上游仓库的技能装进本工作区：

```powershell
# 复制（自包含）
./install-skills-into-workspace.ps1 -Workspace .

# 链接（junction，省空间，上游更新后自动生效）
./install-skills-into-workspace.ps1 -Workspace . -Mode Link
```

## 更新上游技能

```powershell
# 逐个更新三个上游仓库
git -C nature-skills pull --ff-only
git -C research-paper-writing pull --ff-only
git -C scientific-agent-skills pull --ff-only
```

## 本仓库历史说明

远端 `origin/main` 上原有一个 `Initial commit`（仅含一句项目说明）。
该提交与本仓库首个提交历史无关，已于 2026-12-01 通过 `--allow-unrelated-histories`
合并保留，说明文字并入本文件。
