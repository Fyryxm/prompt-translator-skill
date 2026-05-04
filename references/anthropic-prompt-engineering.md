# Anthropic 官方 Prompt Engineering 教程精华

> 来源：anthropics/prompt-eng-interactive-tutorial (35,008★)
> 地址：https://github.com/anthropics/prompt-eng-interactive-tutorial
> 提取时间：2026-04-26

---

## Ch1: 基础 Prompt 结构

Messages API 必需参数：
- model: 模型名
- max_tokens: 最大生成token数（硬停止，可能截断）
- messages: 消息数组，user/assistant交替，第一条必须是user

可选参数：
- system: 系统提示
- temperature: 0=确定性输出（推荐调试/生产用）

---

## Ch2: 清晰直接 (Be Clear and Direct)

**Golden Rule of Clear Prompting**: 把prompt给同事看，看他们能否按指令执行。如果同事困惑，Claude也困惑。

核心原则：
- Claude 没有上下文，只有你给的信息
- 越直接越好，不要暗示
- 想要什么就直接说

技巧：
- 不想要前言？直接说"不要前言"
- 想要一个确定的答案？直接要求"只给一个名字"
- 想要长回答？明确要求"800字以上"

---

## Ch3: 角色提示 (Role Prompting)

给 Claude 分配一个角色来塑造其回答风格和深度。

示例："You are a seasoned career coach with 20 years of experience"

---

## Ch4: 分离数据和指令 (Separating Data and Instructions)

**关键模式**：Prompt Template + 变量替换

```
PROMPT_TEMPLATE = """
分析以下动物的声音：
动物: {ANIMAL}
"""
full_prompt = PROMPT_TEMPLATE.replace("{ANIMAL}", user_input)
```

要点：
- 用变量名清晰标记替换位置
- 确保 Claude 知道哪里是指令，哪里是用户输入
- 模板可以有多个变量
- 使用 XML 标签或特殊分隔符区分指令与数据

---

## Ch5: 格式化输出和替 Claude 说话

控制输出格式的方法：
- 明确指定格式要求
- 用 assistant 消息开头引导方向
- 示例比描述更有效

---

## Ch6: 预认知/逐步思考 (Thinking Step by Step)

**核心洞察**：让 Claude 先思考再回答，可以显著提高准确性。

但有一个关键条件：**思考必须在输出中可见**。如果你要求 Claude "想但不输出思考过程"，那实际上没有思考发生。

技巧：
- 用 `<brainstorm>` 标签让 Claude 在里面思考
- 分步骤列出思考过程
- Claude 有时会受顺序影响（倾向选第二个选项）

---

## Ch7: 少样本提示 (Few-Shot Prompting)

**极有效**的方法，用于：
- 获得正确答案
- 获得正确格式的答案

关键概念：
- Zero-shot = 0个示例
- One-shot = 1个示例
- Few-shot = 3-5个示例

优于文字描述的场景：给出3-5个正确格式的示例，比写一页格式说明更有效。

示例选择注意：
- 标签要平衡（避免多数标签偏差）
- 顺序要随机化（避免近因偏差）
- 用 assistant turn 开头引导

---

## Ch8: 避免幻觉

策略：
- 让 Claude 先找相关引用，再基于引用回答
- 承认不确定性："如果你不确定，请说不知道"
- 分步验证

---

## Ch9: 从零构建复杂 Prompt (Complex Prompts from Scratch)

**推荐的复杂 Prompt 结构**（按顺序）：

1. **User Role/Persona** - 用户角色设定
2. **Context/Background** - 背景信息
3. **Task Description** - 任务描述
4. **Tone/Style Guidelines** - 语气风格
5. **Examples** - 示例（few-shot）
6. **Output Format** - 输出格式
7. **Rules/Constraints** - 规则约束
8. **Evaluation Criteria** - 评估标准

**关键建议**：
- 先用所有元素让prompt工作，然后再精简
- 不要一开始就过度优化
- Prompt engineering 是科学实验：试验、观察、迭代
- 某些元素的顺序很重要，某些不重要

---

## Ch10附录: Prompt链式调用

把复杂任务拆成多个连续prompt：
- 每步处理一部分
- 上一步的输出作为下一步的输入
- 比一个大prompt更可控

工具使用：定义函数让 Claude 调用
搜索与检索：RAG 模式

---

## Anthropic 最佳实践速查

| 策略 | 一句话 |
|------|--------|
| 清晰直接 | 把prompt给同事看，看他们能否执行 |
| 角色设定 | "You are a [role] with [expertise]" |
| 数据分离 | 模板+变量，XML标签区分 |
| 逐步思考 | `<thinking>` 标签，思考必须可见 |
| 少样本 | 3-5个正确示例 > 1页文字说明 |
| 防幻觉 | 先引用再回答，承认不确定 |
| 复杂结构 | 8要素按序组合，先全后简 |
| 链式调用 | 大任务拆小步，逐步传递 |
