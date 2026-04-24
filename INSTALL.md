# Install — meeting-summary skill

一个**纯文本处理**的 meeting summary skill,无外部依赖,兼容 Claude Code 和 OpenClaw。

## 快速安装

拿到 `meeting-summary/` 目录后,把**整个目录**放到你的 agent runtime 对应的 skill 加载路径即可。重启/下次对话就生效。

### Claude Code

```
~/.claude/skills/meeting-summary/
```

### OpenClaw

三个路径都行(OpenClaw 的 skill 加载 precedence):

```
<workspace>/skills/meeting-summary/       # 工作区级,最高优先级
~/.agents/skills/meeting-summary/          # 个人 agent 级
~/.openclaw/skills/meeting-summary/        # 本地管理级
```

个人用推荐 `~/.openclaw/skills/`。团队共享工作区推荐 `<workspace>/skills/`。

### 其他 AgentSkills 兼容 runtime

skill 遵循 AgentSkills 格式(`SKILL.md` + YAML frontmatter + `references/`),任何兼容 runtime 放到其 skill 目录都能用。

## 前置条件(强制)

**无**。skill 只需要 runtime 提供 `Read` 工具(所有主流 agent runtime 都内置)。

## 可选增强

skill 在处理补充材料时,如果 runtime 里**额外装了**下面这些 skill,会自动用上;没装就降级请用户把材料转成文本贴进来,不会报错。

| 补充材料 | 额外 skill(如有) |
|---|---|
| `.docx` | 任何 docx 处理 skill(如 `anthropic-skills:docx`) |
| `.pdf` | 任何 pdf 处理 skill(如 `anthropic-skills:pdf`) |
| 飞书文档 URL | `lark-doc` + `lark-cli` 二进制 |
| Obsidian 笔记路径 | `obsidian` / `obsidian-cli`(也可以不装,`Read` 工具本身就能读 `.md`) |

## 验证安装

重启 agent 后,开一个新对话,说:

> 帮我整理一下会议纪要:[粘贴一段转录稿]

如果 skill 装对了,agent 会先读转录稿 → 推测会议类型 → 识别模糊点 → 给你推荐大纲 → 问你有没有补充材料要给。如果没有任何反应(直接开始总结),说明 skill 没被 runtime 加载,检查路径。

## 升级

团队用到出新版本时,直接用新目录**整个替换**老目录即可。没有数据库/缓存要处理。
