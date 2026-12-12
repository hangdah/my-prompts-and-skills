# my-prompt-and-skills

个人自用的 Prompt 与 Skill 集合仓库，用于沉淀日常可复用的提示词和 Claude Code 技能。

## 目录结构

```
.
├── Prompts/   # 提示词
└── Skills/    # Claude Code 技能
```

## Prompts

| 文件 | 用途 |
|---|---|
| [提取word.md](Prompts/提取word.md) | 解析 Word/PDF 文件，逆向提取精确排版规范并生成 `format.md`，用于制作 LaTeX 模板 |

## Skills

存放可复用的 Claude Code skill。每个 skill 一个子目录，目录内包含 `SKILL.md`（含 frontmatter：`name` / `description`）。

> 目前为空，后续补充。

## 使用方法

- **Prompt**：打开对应 `.md` 文件，复制内容到对话中使用。
- **Skill**：将 skill 子目录复制到 `~/.claude/skills/`（全局）或项目内 `.claude/skills/`（项目级）后即可通过 `/skill-name` 调用。

## 说明

个人仓库，内容会持续更新。
