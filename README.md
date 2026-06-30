# Minimum Viable Knowledge — 最小必要知识切割法

一套给 AI agent 用的"进入新领域"skill。当你说"我想学 XX""用 AI 做 XX 需要知道什么"时触发。任何支持 skill / system prompt / custom instruction 的 AI 系统都能装——Claude、ChatGPT、Gemini、DeepSeek、Hermes Agent、Cursor、自定义 GPT，都通用。

## 它解决什么问题

你应该见过这种场景：你想学一个全新的东西，手边有一个什么都能问的 AI，但你发现——自己连第一个问题都问不出来。

不是不知道答案，是不知道该问什么。AI 在那儿等着，你却大脑一片空白。

这不是 AI 不够强，是你手里缺一样东西：**最小必要知识**——刚好够你判断这事能不能做、知道第一步往哪迈、遇到问题能问出对的问题的那一点点骨架知识。

没有它，AI 给你的每个答案都是孤岛——你不知道它该放在哪，也不知道下一步该问什么。

本 skill 不输出学习清单（市面一堆），而是用一套固定的切割标准，切出"进门所需的最小骨架"：

- **三块封顶** — 不是 20 个知识点的学习路径，是认知地图的骨架轮廓
- **每块过三关** — 判断关 / 起步关 / 提问关，三关有一关过不了就剔除
- **每块都要回答"为什么没它进不了门"** — 区分门槛知识和锦上添花
- **分清知识和能力** — 知识可向 AI 按需获取，能力（判断力、审美、经验）得自己攒

切完不结束——进入边做边学，遇到不会的随时问 AI，现教现帮。做到一定程度，可衔接费曼法验证哪块真懂了、哪块还虚。

## 怎么装

### 用 Claude（Projects / Custom Instructions）

把 `SKILL.md` 整个粘到 Project 的 Custom Instructions 里。开始对话时说"我想进入 XX 领域"，skill 会自动触发。

### 用 ChatGPT（Custom GPT）

在 GPT 的 Instructions 里粘 `SKILL.md`。开头加一句："When the user says they want to learn a new field, follow the cutting rules in the instructions."

### 用 Cursor / Cline / 其他 AI IDE

放到 `.cursorrules` 或 `.cline_custom_instructions.md` 之类的项目根文件里。用 `@` 引用 `SKILL.md`。

### 用 Hermes Agent

```bash
mkdir -p ~/.hermes/skills/learning/minimum-viable-knowledge
cd ~/.hermes/skills/learning/minimum-viable-knowledge
git clone https://github.com/hanxing-AI/minimum-viable-knowledge-skill.git .
```

### 用 OpenAI Assistants API / 任何支持 system prompt 的工具

`SKILL.md` 就是 system prompt 的一部分。把整个文件内容塞进 instructions 字段。

## 文件结构

```
minimum-viable-knowledge-skill/
├── SKILL.md          ← 主文件（切割标准 + 流程 + 自检清单）
├── README.md         ← 你正在看的这个
├── LICENSE           ← MIT
└── .gitignore
```

## 设计理念

这个 skill 的核心洞察来自一个简单的事实：AI 解决的是"不知道怎么做"，没解决"不知道做什么"和"不知道自己缺什么"。

在 AI 时代，知识获取成本被压到接近零（随时问 AI），所以不需要提前囤积。但判断力、审美、经验这些"能力"没法按需获取——它们是门槛之外的东西，得自己攒。

最小必要知识就是这两者之间的分界线：刚好够你开口、够你下场、够你问出对的问题。剩下的，边干边补。

详细的方法论推演见 SKILL.md 里的四把尺子（切割标准）和 Disease→Cure 表（常见错误模式）。

## 与 feynman-method 互补

- **minimum-viable-knowledge**：管"最快摸到门"——进新领域前用
- **feynman-method**：管"验证真懂了"——做了一阵后用

两个连起来是进新领域的完整闭环：摸到门 → 动手做 → 验证哪块真懂。

feynman-method 仓库：https://github.com/hanxing-AI/feynman-method-skill

## License

MIT — 随便用、改、商用、闭源衍生都行，标个出处就行。

## 二次开发欢迎

这个 skill 设计成通用骨架。你可以：

1. 加你自己领域的切割案例（存到 references/ 下）
2. 调整三把尺子的具体判据适配你的场景
3. 跟费曼法 skill 组合成你自己的学习闭环
4. 每次踩坑都回流
