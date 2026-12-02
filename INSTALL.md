# 安装说明 · novel-master-404w v2.1.0

本技能遵循通用的 **Agent Skills** 规范：根目录 `SKILL.md` + YAML frontmatter，可选 `scripts/` `references/` `assets/`。frontmatter 的 `name` 必须与安装目录名一致（本技能为 `novel-master-404w`）。同一份源码可安装到下表各 Agent，**无需修改内容**。

> ⚠️ 安装时请复制**整个技能目录**，不要只复制 `SKILL.md`，否则 `scripts/`、`references/`、`assets/` 会缺失导致功能不可用。
> ⚠️ 目录层级必须是 `skills/novel-master-404w/SKILL.md`，解压后不要再套一层同名目录。
> 装完后**新开一个对话**才会加载技能（技能元数据在会话开始时注入）。

## 方式速查

| Agent | 安装方式 | 用户级目录（所有项目可用） | 项目级目录（仅当前项目） |
|---|---|---|---|
| **WorkBuddy** | 图形界面导入 ZIP，或直接放目录 | `~/.workbuddy/skills/novel-master-404w/` | `<项目>/.workbuddy/skills/novel-master-404w/` |
| **Claude Code** | 直接放目录 | `~/.claude/skills/novel-master-404w/` | `<项目>/.claude/skills/novel-master-404w/` |
| **CodeBuddy Code** | 直接放目录 | `~/.codebuddy/skills/novel-master-404w/` | `<项目>/.codebuddy/skills/novel-master-404w/` |
| **Cursor** | 直接放目录 | `~/.cursor/skills/novel-master-404w/` 或 `~/.agents/skills/novel-master-404w/` | `<项目>/.cursor/skills/novel-master-404w/` 或 `<项目>/.agents/skills/novel-master-404w/` |
| **豆包工作 / 其他兼容 Agent** | 客户端上传文件夹或 ZIP | `~/.agents/skills/novel-master-404w/` | `<项目>/.agents/skills/novel-master-404w/` |

## 各平台步骤

### 1. WorkBuddy

- **推荐（图形界面）**：设置 → 技能 → 添加技能 → 上传技能包，选择本仓库 Release 中的 `novel-master-404w-v2.1.0.zip`。
- **命令行**：

```bash
mkdir -p ~/.workbuddy/skills
cp -R . ~/.workbuddy/skills/novel-master-404w
```

- 项目级：放到 `<项目>/.workbuddy/skills/novel-master-404w/`，随仓库提交即可团队共享。
- 调用：新对话中直接说需求自动触发，或用 `@novel-master-404w` 显式调用。

### 2. Claude Code

```bash
mkdir -p ~/.claude/skills
cp -R . ~/.claude/skills/novel-master-404w

# 项目级（随仓库提交，团队共享）
mkdir -p <项目>/.claude/skills && cp -R . <项目>/.claude/skills/novel-master-404w
```

会话启动时自动加载；也可在对话中用 `/novel-master-404w` 显式调用。

### 3. CodeBuddy Code

```bash
mkdir -p ~/.codebuddy/skills
cp -R . ~/.codebuddy/skills/novel-master-404w

# 项目级
mkdir -p <项目>/.codebuddy/skills && cp -R . <项目>/.codebuddy/skills/novel-master-404w
```

CodeBuddy Code 扫描用户级 `~/.codebuddy/skills/` 与项目级 `.codebuddy/skills/`。

### 4. Cursor

```bash
mkdir -p ~/.cursor/skills
cp -R . ~/.cursor/skills/novel-master-404w

# 或使用通用 agents 目录
mkdir -p ~/.agents/skills && cp -R . ~/.agents/skills/novel-master-404w
```

Cursor 同时扫描 `.cursor/skills/`、`.agents/skills/`，并兼容 `.claude/skills/`。项目级放到 `<项目>/.cursor/skills/novel-master-404w/`。输入 `/novel-master-404w` 调用。

### 5. 豆包工作 / 其他兼容 Agent

客户端「技能」页 →「+ 添加」→「上传技能」，选择整个文件夹或 Release ZIP。要求压缩包根目录有 `SKILL.md`，且 YAML 含 `name` / `description`——本技能已满足。若某 Agent 仅接受单个 Markdown 作为技能正文，请把 `SKILL.md` 作为正文导入，`scripts/`、`references/`、`assets/` 作为附件或工作区文件一并上传。

## 用 Release ZIP 安装（跨 Agent 通用）

Release 附件 `novel-master-404w-v2.1.0.zip` 内部结构：

```
novel-master-404w/
├── SKILL.md
├── scripts/
├── references/
└── assets/
```

解压后把整个 `novel-master-404w/` 目录放进上面任一 Agent 的 skills 目录，**不要**再套一层同名目录。

## 环境变量（可选）

本技能为跨平台设计，可用环境变量覆盖默认路径：

NOVELS_ROOT：小说项目数据根目录，默认当前工作目录下的 novels/（兼容旧 ~/.qclaw/workspace/novels）。
- `AGENT_SKILLS_DIR`：本技能所在的 skills 根目录（供跨技能调用定位，如 `~/.workbuddy/skills`）。

## 验证安装

```bash
# 1. 确认目录结构完整
ls <agent-skills-dir>/novel-master-404w/SKILL.md
# 2. 脚本自检
python scripts/init_book.py --help
```

## 来源与版本

- 上游：https://github.com/bbroot/novel-master
- 当前版本：**v2.1.0**（详见 SKILL.md frontmatter 的 `version` 字段）
- 许可证：见仓库 LICENSE（若有）
