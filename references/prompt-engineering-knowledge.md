# Prompt Engineering 知识库

> 来源：Anthropic 官方文档、PromptingGuide.ai、Lilian Weng 博客、OpenAI 文档、Context Engineering Survey
> 整理时间：2026-03-12 (OpenClaw) / 2026-04-26 (Hermes 移植+增强)
> 增强来源：anthropics/prompt-eng-interactive-tutorial (35k★)、Meirtz/Awesome-Context-Engineering (3k★)、BoundaryML/baml (8k★)

---

## 一、核心概念

### 什么是 Prompt Engineering？

"Prompt Engineering 是与 LLM 沟通以引导其行为的方法，无需更新模型权重。" — Lilian Weng

**本质**：对齐（Alignment）+ 可控性（Steerability）

**关键洞察**：
- 这是一门实证科学，效果在不同模型间差异很大
- 需要"大量实验 + 启发式方法"
- 有些论文不值得 8 页，核心技巧几句话就能说清

---

## 二、基础技术

### 2.1 Zero-shot
直接给任务，不给示例。适用：简单任务、模型已理解的任务

### 2.2 Few-shot
给 3-5 个示例，让模型理解期望。

**关键发现**（Zhao et al. 2021）：
- Majority Label Bias: 示例标签分布不均 -> 保持标签平衡
- Recency Bias: 模型倾向重复最后的标签 -> 随机化顺序
- Common Token Bias: 模型倾向生成常见词 -> 校准概率

**示例选择技巧**：语义相似性、多样性、对比学习、不确定性采样

### 2.3 Instruction Prompting
直接用指令代替示例。技巧：指定目标受众、安全边界、具体明确。

---

## 三、进阶技术

### 3.1 Chain-of-Thought (CoT)
"Let's think step by step." 激活推理能力，减少跳步错误。

### 3.2 ReAct (Reasoning + Acting)
交替推理和行动。可追溯、可解释。

### 3.3 Self-Consistency
多次采样取共识。适用：需要高置信度的任务。

### 3.4 Tree of Thoughts (ToT)
探索多条推理路径。适用：复杂决策、创意任务。

### 3.5 Meta Prompting
用 LLM 生成/优化提示词。核心：提示词本身可以用提示词优化。

---

## 四、优化技术

### 提示词优化流程
1. 定义成功标准
2. 写初版提示词
3. 测试 + 收集失败案例
4. 分析失败原因
5. 迭代优化

### 常见问题与解决
| 问题 | 解决方案 |
|------|---------|
| 输出不一致 | 增加示例、明确格式 |
| 幻觉 | CoT + RAG + 验证 |
| 理解错误 | 澄清指令、分割任务 |
| 格式混乱 | 明确输出模板 |
| 遗漏要点 | 检查清单 |

---

## 五、实战模板

### 通用结构
```
## Role [角色定义]
## Context [背景信息]
## Task [具体任务]
## Requirements [要求]
## Constraints [限制]
## Output Format [输出格式]
## Examples [示例]
```

### 一句话技巧速查
| 技巧 | 一句话 |
|------|--------|
| CoT | "Let's think step by step" |
| 角色 | "You are a [role] with [experience]" |
| 格式 | "Output in [format]: [template]" |
| 限制 | "Do NOT [restriction]. MUST [requirement]" |
| 验证 | "Before finalizing, check: [criteria]" |

### 场景选择
| 场景 | 推荐 |
|------|------|
| 简单分类 | Few-shot (3-5 示例) |
| 复杂推理 | CoT + Few-shot |
| 需要工具 | ReAct |
| 高一致性 | Self-Consistency |
| 创意生成 | 角色设定 + 风格指南 |
| 代码生成 | PAL + 输出模板 |
| 知识问答 | RAG + CoT |

---

> 整理者：Rex
> 用途：支持 prompt-translator skill
> 关联文件：anthropic-prompt-engineering.md (Anthropic教程精华), context-engineering-survey.md (Context Engineering综合调研)

---

## 六、OpenAI 官方 6 大策略

> 来源：platform.openai.com/docs/guides/prompt-engineering

### 策略1: Write clear instructions (写清晰的指令)
- 包含细节：任务、格式、长度、风格
- 让模型扮演特定角色
- 用分隔符（```、"""、###）明确区分输入部分
- 明确完成任务所需的步骤
- 提供示例
- 指定输出长度

### 策略2: Provide reference text (提供参考文本)
- 让模型用参考文本回答（减少幻觉）
- 让模型带引用回答（可追溯性）

### 策略3: Split complex tasks (拆分复杂任务)
- 用意图分类把相关任务分组
- 对长对话做摘要/过滤
- 分步总结长文档

### 策略4: Give the model time to "think" (给模型思考时间)
- 不要让模型立即给最终答案
- 用 CoT 让模型先推理
- 可以让模型自己先尝试解决问题再比对答案
- 内心独白（隐藏推理过程但保留推理质量）

### 策略5: Use external tools (使用外部工具)
- 用 embeddings 实现高效知识检索
- 用代码执行做精确计算
- 让模型调用外部 API/函数

### 策略6: Test systematically (系统性测试)
- 参考黄金标准答案评估输出
- 用 API 做自动化测试
- 统计显著性检验

---

## 七、Google Gemini Prompting 策略

> 来源：ai.google.dev/gemini-api/docs/prompting-strategies

### 核心建议

1. **Be specific and detailed**: 任务描述越具体越好
2. **Use examples**: Few-shot 效果优于 zero-shot
3. **Instructions over constraints**: 告诉模型"做什么"比"不做什么"更有效
4. **Iterate**: Prompt 工程是迭代过程
5. **Structure your prompts**: 用清晰的结构组织 prompt

### Gemini 特有技巧

- 系统指令(system instruction)可以控制模型行为
- 用 JSON schema 约束输出格式
- grounding（搜索增强）减少幻觉
- 代码执行能力可用于数学/数据分析

---

## 八、Context Engineering（2026 前沿）

### 核心定义

```
context = Assemble(instructions, knowledge, tools, memory, state, query)
```

Context Engineering 把 prompt 工程升维为系统级上下文管理。

### 从 Prompt Engineering 到 Agent Engineering

2026年的重心已从"如何打包最好的prompt"转向：
- Agent 运行时状态管理
- 记忆系统和持久化
- 工具/协议互操作性
- 项目级记忆（如 CLAUDE.md, .cursorrules）
- 可观测性（trace-first observability）

### 生产环境关键问题

1. 状态该留在 prompt 里还是外部化？
2. 长线程如何压缩不丢关键信息？
3. 规则如何按路径/任务条件加载？
4. 缓存如何与记忆新鲜度平衡？

详见：context-engineering-survey.md
