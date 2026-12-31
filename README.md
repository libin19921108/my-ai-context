# my-ai-context

> 一份给 AI 读的个人上下文。换任何 AI 工具，不用重新讲一遍自己的习惯。

---

## 这是什么

不是简历，不是博客，也不是"人设"。

是**给大模型看的说明书**——告诉它：该怎么跟我说话、给我什么格式、我不要什么。

每换一个 AI（ChatGPT / Claude / 豆包 / Cursor / 任何 API），贴一条链接或一段话，它就知道该怎么回答我。

---

## 怎么用

### 方式一：给链接（推荐）

```
先读这个再回答我：
https://raw.githubusercontent.com/libin19921108/my-ai-context/main/AI-CONTEXT.md

读完后按里面的偏好来：结论先给、分点、给具体数字、多选项时只推荐一个。
```

### 方式二：直接粘贴

把 [`AI-CONTEXT.md`](./AI-CONTEXT.md) 全文复制，贴到对话开头。

### 方式三：配置成默认

- **ChatGPT** → 放进 Custom Instructions 或 Project 知识库
- **Claude** → 上传到 Project Knowledge
- **Cursor / Windsurf** → 放进项目根目录，改名 `AI.md` 或 `.cursorrules`
- **API** → 拼在 system prompt 前面

各种工具的具体操作见 [`prompts/copy-paste.md`](./prompts/copy-paste.md)。

---

## 目录

```
my-ai-context/
├── AI.md                      ← 给 AI 的入口（读取顺序）
├── AI-CONTEXT.md              ← 单文件版，只喂这一份也够
├── profile/
│   ├── preferences.md         ← 输出格式、语气、禁忌（最细）
│   └── me.md                  ← 身份与能力边界
├── methods/
│   ├── research-method.md     ← 信息不全时怎么做研究
│   └── decision-framework.md  ← 高成本决策怎么判断
└── prompts/
    └── copy-paste.md          ← 各工具的实际调用话术
```

---

## 这份库里最有价值的两个东西

不是"我是谁"，是两套方法：

**1. [`methods/research-method.md`](./methods/research-method.md)**
从一次真实的四轮推翻重来的研究里抽出来的六条方法：怎么分辨两套口径、怎么用硬指标校验软判断、什么时候该换模型而不是调权重、怎么把两个绑死的目标解耦。

**2. [`methods/decision-framework.md`](./methods/decision-framework.md)**
高成本不可逆决策的判断顺序：先看硬截止日、再算截止日前**实际能动用**的钱、把"最差情况可承受性"排在"收益上限"前面。

---

## 为什么公开

因为这套东西的价值不在隐私，在方法。

任何人拿去做自己那份，都比从零开始强。房子、金额、单位名称这些不在这里，所以可以放心贴给任何 AI。

---

## 维护

- 顶部有版本日期，超过半年记得核实时效内容
- 想改偏好，只改 `profile/preferences.md`，其余文件引用它
- 想让新 AI 立刻上手，只喂 `AI-CONTEXT.md`

---

## 一句话

> 与其每次跟 AI 解释一遍自己，不如把解释写成一个文件，然后给链接。
