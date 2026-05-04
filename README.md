# Prompt Translator — 模糊需求翻译器

把 AI 对话中的模糊需求自动翻译为结构化精确提示词。

当用户说"帮我写个东西"/"优化代码"/"做个XX"的时候，Prompt Translator 自动介入，3 步完成需求翻译，减少无效轮次。

## 核心思路

```
模糊需求 → 意图识别 → Context 6维度分解 → 精确提示词 → 执行
```

不是简单地把话说清楚，而是用 **Anthropic 8 要素** + **Context 6 维度** + **BAML 函数式思维** 做结构化补齐——自动从项目文件结构、对话历史、用户偏好中补全缺失信息。

## 工作流程

### Step 1: 意图识别
- 提取核心意图
- 检测缺失的关键参数
- 从对话历史/项目结构推断隐含上下文

### Step 2: 精确化翻译
把模糊需求转化为包含完整要素的提示词：

| 要素 | 说明 |
|------|------|
| Role/Persona | 角色设定 |
| Context/Background | 项目背景、当前状态 |
| Task Description | 具体要做什么 |
| Tools Available | 可用工具 |
| Memory/History | 对话历史、用户偏好 |
| Examples (Few-shot) | 格式示例 |
| Output Format | 输出格式 |
| Constraints/Rules | 约束和边界条件 |

### Step 3: 确认或直接执行
- 低风险/意图明确 → 直接执行
- 有歧义/需要选择 → 列出选项让用户确认

## 示例

```
用户: "做个量化策略"

翻译: "创建一个量化交易策略脚本：
  1. 语言: Python
  2. 策略类型: 均线交叉
  3. 数据源: tushare (项目已有)
  4. 输出: 信号 + 回测报告
  5. 推送到 Telegram"

用户: "加个止损"

翻译: 
  - 在 score_stock 的 exit 条件中加 ATR 动态止损
  - 参数: ATR倍数=1.5, 强制盈亏比>=1.5
  - 修改文件: signals.py
  - 直接执行
```

## 设计原则

- **第一性原理**: 从缺失什么出发，而不是从模板出发
- **少即是多**: Few-shot (3-5 示例) > 一页文字说明
- **函数式思维**: 每个 prompt 是函数——明确输入参数、输出类型、边界条件
- **安全边界**: 数据上传/删除/支付操作必须确认

## 知识库

`references/` 目录包含：

- `prompt-engineering-knowledge.md` — CoT/ReAct/ToT/Self-Consistency 等核心技术速查
- `anthropic-prompt-engineering.md` — Anthropic 官方教程 10 章精华提取
- `context-engineering-survey.md` — Context Engineering 前沿调研 (BAML/Agent Harness)

## 使用方式

### 作为 AI Agent 的 System Prompt 补充

直接把 `SKILL.md` 注入到 Agent 的上下文或 system prompt 中，Agent 会在检测到模糊需求时自动触发翻译流程。

### 作为 Prompt 工程参考

直接查阅 `references/` 中的知识库，用于手动编写高质量提示词。

### 触发条件

当用户输入匹配以下模式时自动激活：

| 输入 | 特征 |
|------|------|
| "帮我写个东西" | 无目标、语言、功能 |
| "优化这个代码" | 无优化方向 |
| "分析数据" | 无数据源、方法、格式 |
| "做个XX" | 缺技术细节 |
| 任何不完整指令 | 缺关键参数 |

## 版本历史

- **v3.0** (2026-04-27): Context 6 维度分解 + BAML 函数式思维 + Agent Harness 思维
- **v2.0** (2026-04-26): Anthropic 8 要素模板 + 知识库整合
- **v1.0** (2026-04-17): 基础触发检测 + 意图识别 + 翻译流程

## License

MIT License © 2026 [Fyryxm](https://github.com/Fyryxm)
