# meeting-summary

一个**纯文本处理**的 Claude / OpenClaw skill,把工作会议转录稿整理成详尽但非逐字稿的结构化总结。

## 特点

- **零依赖** — 输入是转录稿文字,不是录音(自己用飞书妙记等工具拿转录稿)
- **每次先对齐大纲** — 每个会议重点不一样,skill 先推荐大纲,用户 y/n/调之后再生成
- **主动索取 context** — 转录稿里有人名/缩写/外部引用歧义时,skill 会问用户要背景材料
- **双输出** — Markdown 贴对话 + 生成 Word `.docx` 文档给不用 markdown 的同事
- **兼容 Claude Code + OpenClaw** — AgentSkills 格式,任何兼容 runtime 都能跑

## 快速安装

拿到目录后整个放到 runtime 的 skill 加载路径:

```bash
# Claude Code
git clone https://github.com/JoleneGao/meeting-summary ~/.claude/skills/meeting-summary

# OpenClaw(工作区级)
git clone https://github.com/JoleneGao/meeting-summary <workspace>/skills/meeting-summary
```

详细路径和 fallback 见 [INSTALL.md](INSTALL.md)。

## 怎么用

装好之后,新开对话说:

> 帮我整理这个会议纪要:[粘贴转录稿] / [文件路径]

skill 会:
1. 读转录稿 → 推测会议类型(周会/1on1/跨部门/客户/脑暴/决策/复盘)
2. 识别模糊点(人名/缩写/外部引用/共麦/听不清)
3. 给你推荐大纲,问你有没有补充材料(花名册/议程/上次纪要/文档)
4. 按确认的大纲生成总结 → markdown 贴对话 + 自动转 Word 保存到桌面

## 文件结构

```
meeting-summary/
├── SKILL.md                       # 主入口,工作流 + 生成原则
├── INSTALL.md                     # 各 runtime 的安装路径
├── README.md                      # 本文件
└── references/
    ├── meeting-types.md           # 7 种会议类型图谱 + 叠加维度
    ├── summary-template.md        # 默认总结结构 + 按类型叠加规则
    └── context-gathering.md       # Step 3 交互文案 + 补充材料读取
```

## License

MIT
