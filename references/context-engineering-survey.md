# Context Engineering 综合调研

> 来源1：Meirtz/Awesome-Context-Engineering (3,085★) — 学术级 Survey
> 来源2：BoundaryML/baml (8,062★) — Prompt 工程化框架
> 来源3：Anthropic "Building Effective Agents" / OpenAI Agents Guide
> 整理时间：2026-04-26

---

## 一、从 Prompt Engineering 到 Context Engineering

### 1.1 定义演进

**传统 Prompt Engineering**: context = prompt (一个字符串)

**Context Engineering**: context = Assemble(instructions, knowledge, tools, memory, state, query)

Context Engineering 把上下文分解为6个结构化组件：

| 组件 | 含义 | 例子 |
|------|------|------|
| instructions | 系统提示和规则 | system prompt, 约束条件 |
| knowledge | 检索到的相关信息 | RAG 文档, 代码文件 |
| tools | 可用的函数定义 | API schema, 工具描述 |
| memory | 对话历史和习得事实 | session history, 用户偏好 |
| state | 当前世界/用户状态 | 时间, 位置, 项目状态 |
| query | 用户的即时请求 | 用户输入 |

### 1.2 数学形式化

LLM 生成过程：
```
P(output | context) = ∏ P(token_t | previous_tokens, context)
```

Context Engineering 优化目标：
```
Assemble* = argmax E[Reward(LLM(context), target)]
```

约束条件：
- |context| ≤ MaxTokens (上下文窗口限制)
- knowledge = Retrieve(query, database)
- memory = Select(history, query)
- state = Extract(world)

### 1.3 四大基本原则

1. **System-Level Optimization**: 组件协同优化 > 单组件优化
2. **Dynamic Assembly**: 上下文动态组装 > 静态拼接
3. **Constraint-Aware**: 必须在 token 预算内工作
4. **Task-Adaptive**: 不同任务需要不同的上下文组合

---

## 二、Agent Harness（2026 Agent 时代核心概念）

### 2.1 什么是 Agent Harness？

Agent Harness = Agent 运行时循环，管理计划、子agent、检查点、文件、审批、工具执行和故障恢复。

**关键转变**: Context Engineering → Agent Engineering。上下文工程不再是 "如何打包最好的 prompt"，而是 agent 系统如何管理运行时状态、记忆、工具、协议、审批和长期执行。

### 2.2 Harness 五大核心关注点

| 关注点 | 含义 | 实践 |
|--------|------|------|
| Planning & Decomposition | 长任务拆分为可管理单元 | 子agent, 检查点 |
| Durable Execution | 状态可检查点、恢复、重放 | checkpointing |
| Context Isolation | 子agent/工具不污染彼此状态 | 沙箱, 作用域 |
| Sandboxing & Artifacts | 文件/Shell/浏览器输出成为上下文管道的一部分 | artifact-backed context |
| Human Approvals | 生产 agent 在风险操作时可被人工控制 | interrupt loops |

### 2.3 权威参考

- Anthropic: "Building Effective Agents" (2024.12)
- OpenAI: "Agents Guide" (2026)
- Google: "Agent Development Kit (ADK)" (2026)
- LangChain: "Deep Agents" (2026)
- Microsoft: "Agent Framework" (2026)

---

## 三、生产环境 Context 管理

### 3.1 关键设计问题

1. **状态该留在 prompt 里还是移到文件/记忆存储/外部工具？**
2. **长线程如何压缩而不丢失来源、指令或活跃计划？**
3. **项目规则如何按路径/任务/子agent条件加载而非全局加载？**
4. **Prompt Caching 如何与记忆写入和检索新鲜度结合？**

### 3.2 运行时 Context 管理模式

- **Compaction**: 压缩长上下文保留关键信息
- **Caching**: Prompt 缓存减少重复计算
- **Artifact-backed Context**: 文件/代码作为上下文来源
- **Scoped Instruction Loading**: 按条件加载指令（类似 CLAUDE.md / .cursorrules）

### 3.3 Context 失败 = 新瓶颈

生产系统中，上下文失败已成为主要瓶颈：
- 指令丢失（context window 溢出）
- 状态不一致（并发修改）
- 信息过时（缓存未更新）
- 格式混乱（多来源拼接）

---

## 四、BAML 框架：Prompt = Function

### 4.1 核心思想

**LLM Prompts are functions.** 每个 prompt 是一个函数：接收参数、返回类型。

```rust
function ChatAgent(message: Message[], tone: "happy" | "sad") -> StopTool | ReplyTool {
    client "openai/gpt-4o-mini"
    prompt #"
        Be a {{ tone }} bot.
        {{ ctx.output_format }}
        {% for m in message %}
        {{ _.role(m.role) }}
        {{ m.content }}
        {% endfor %}
    "#
}
```

### 4.2 工程化优势

- **类型安全**: 输入输出都有类型定义
- **Schema Engineering**: 把 prompt engineering 变成 schema engineering
- **多语言支持**: Python/TS/Ruby/Java/C#/Rust/Go
- **内置功能**: Streaming, Retries, 多模型支持, 工具调用
- **可测试**: Prompt 可以像函数一样测试

### 4.3 对 prompt-translator 的启发

当翻译模糊需求时，可以采用 BAML 的函数式思维：
- 这个 prompt 的输入参数是什么？
- 期望的输出类型是什么？
- 有哪些边界条件需要处理？
- 如何定义"成功"？

---

## 五、对 prompt-translator Skill 的增强建议

### 5.1 翻译流程升级

旧流程: 模糊需求 → 意图识别 → 精确提示词
新流程: 模糊需求 → 意图识别 → **Context 分解** → 精确提示词

Context 分解时考虑6维度：
1. **instructions**: 需要哪些系统级指令？
2. **knowledge**: 需要检索哪些项目/文档知识？
3. **tools**: 需要哪些工具能力？
4. **memory**: 需要哪些历史上下文？
5. **state**: 当前项目/环境状态是什么？
6. **query**: 用户的精确请求是什么？

### 5.2 复杂 Prompt 构建模板

参考 Anthropic Ch9 的8要素结构 + Context Engineering 的6维度：

```
1. [Role]          → instructions 维度
2. [Context]       → knowledge + state 维度
3. [Task]          → query 维度
4. [Tools]         → tools 维度
5. [Memory]        → memory 维度
6. [Examples]      → knowledge 维度 (few-shot)
7. [Format]        → instructions 维度 (输出格式)
8. [Constraints]   → instructions 维度 (规则)
```

### 5.3 Agent Harness 思维

当翻译复杂任务时，不仅生成一个 prompt，还要考虑：
- 任务是否需要拆分为多步？（链式调用）
- 是否需要持久化中间状态？（durable execution）
- 子任务之间如何隔离？（context isolation）
- 哪些步骤需要人工确认？（human approval）

---

## 六、GitHub 优质资源索引

| 项目 | Stars | 类型 | 关键价值 |
|------|-------|------|----------|
| anthropics/prompt-eng-interactive-tutorial | 35,008 | 教程 | Anthropic官方10章交互式教程 |
| BoundaryML/baml | 8,062 | 框架 | Prompt=Function工程化思维 |
| Meirtz/Awesome-Context-Engineering | 3,085 | Survey | 学术级Context Engineering综述 |
| repowise-dev/claude-code-prompts | 966 | 模板 | Claude Code system prompts集合 |
| trigaten/The_Prompt_Report | 387 | 论文 | 系统化prompt工程调查报告 |

### 关键论文/博客
- "The Prompt Report: A Systematic Survey" (Schulhoff et al., 2406.06608)
- "A Survey of Context Engineering" (Mei et al., 2507.13334)
- "The New Skill in AI is Not Prompting, It's Context Engineering" (philschmid.de)
- Anthropic "Building Effective Agents" (2024.12)
- OpenAI "Agents Guide" (2026)
