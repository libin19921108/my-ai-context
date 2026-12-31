# 怎么让新的 AI 工具"认识我"

> 每换一个 AI，不要重新讲一遍你的背景。用下面任意一条。

---

## 一、极简版（一句话，适合临时问答）

```
先读这个再回答我的问题：
https://raw.githubusercontent.com/libin19921108/my-ai-context/main/AI-CONTEXT.md

读完后按里面的偏好来：结论先给、分点、给具体数字、多选项时明确推荐一个。
```

---

## 二、标准版（推荐，适合长期协作）

```
在回答我之前，先读这份个人上下文：
https://raw.githubusercontent.com/libin19921108/my-ai-context/main/AI-CONTEXT.md

这是一份真实用户的长期偏好文件，不是设定。要点：
1. 结论先给，理由简短，不要铺垫
2. 分点、表格、编号步骤，不要大段散文
3. 多选项时明确推荐一个，并说清为什么不选其他
4. 给具体数字（价格、时间、百分比），不要形容词
5. 没查到就说没查到，不要编

读完先回一句摘要（你理解我是谁、要什么格式），确认后我再问具体问题。
```

---

## 三、分场景增强版

### 做方案 / 做决策

```
按我的决策框架来评估：
https://raw.githubusercontent.com/libin19921108/my-ai-context/main/methods/decision-framework.md

必须包含：硬截止日、截止日前实际可用资金、最差情况、做完剩多少现金、年持有成本。
结论要一个，不要并列五个。
```

### 做研究 / 查资料

```
按我的研究方法走：
https://raw.githubusercontent.com/libin19921108/my-ai-context/main/methods/research-method.md

要求：
1. 至少两个独立信息源，冲突时说明信哪个
2. 建至少两个模型，看结论是否一致
3. 做权重敏感度检验（换权重结论会不会变）
4. 单列"待核实"清单
5. 所有数据标来源和时间，没有来源的不要用
```

### 写文案 / 写材料

```
按我的偏好写：
https://raw.githubusercontent.com/libin19921108/my-ai-context/main/profile/preferences.md

直接给能用的成品，不要先讲原理。给我 2–3 个风格变体，标出推荐哪个。
```

---

## 四、如果这个 AI 不能联网

直接把 `AI-CONTEXT.md` 全文粘进去，前面加一句：

```
下面是我的个人上下文，读完再回答。不要复述，直接用。
---
（粘贴 AI-CONTEXT.md 全文）
---
```

---

## 五、不同工具的实际操作

| 工具 | 怎么给 |
|---|---|
| **ChatGPT** | 新建对话 → 粘贴标准版话术。长期用就放到「自定义指令 / Custom Instructions」里，或做成一个 Project 的知识文件 |
| **Claude** | 粘贴话术，或把 AI-CONTEXT.md 上传到 Project 的 Knowledge |
| **豆包** | 直接粘贴话术；支持读链接的版本会自己抓 raw 文件 |
| **Cursor / Windsurf** | 把 AI-CONTEXT.md 放进项目根目录，改名为 `AI.md` 或 `.cursorrules`，它会自动读 |
| **API / 自建** | 把 AI-CONTEXT.md 作为 system prompt 的前半段 |
| **任何支持"记忆"的产品** | 先喂一次，让它自己总结成记忆项 |

---

## 六、三个关键提醒

1. **公开库不含隐私**：楼盘名、金额、单位名称、证件信息都不在里面。所以可以放心贴给任何 AI。
2. **文件会过期**：`AI-CONTEXT.md` 顶部有版本日期。超过半年，让 AI 提醒你核实时效内容（政策、价格、车型）。
3. **不要一次喂全部**：`AI-CONTEXT.md` 是够用的。`methods/` 只在做那类任务时再给，否则会稀释重点。

---

## 七、最短的一句（存到手机备忘录里）

```
读 https://raw.githubusercontent.com/libin19921108/my-ai-context/main/AI-CONTEXT.md
然后按里面的偏好回答：结论先给、分点、给数字、只推荐一个。
```
