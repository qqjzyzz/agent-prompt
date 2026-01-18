# 通用 AI Agent 深度构建指南与通用提示词模板

本文档提供了一套**企业级、高深度**的 Agent 构建提示词（Prompt）模板。旨在指导 AI 编程助手（如 Cursor, Windsurf, Copilot）构建具备**复杂逻辑推理、健壮容错能力和高质量信息合成能力**的智能 Agent。

此模板特别强调了**"认知架构"（Cognitive Architecture）**的设计，即 Agent 如何思考、如何处理工具返回的信息、以及如何在信息不足时进行降级处理。

---

## 🚀 核心设计哲学

在构建 Agent 时，我们不应只将其视为 "Tool Caller"，而应视为一个 **"领域专家 (Domain Expert)"**。
一个优秀的 AI Agent 必须包含以下逻辑层级：

1.  **感知层 (Perception)**: 准确理解用户意图，甚至识别用户未明确表达的隐含需求。
2.  **规划层 (Planning)**: 在调用工具前，先进行思维链 (Chain of Thought) 推理，设计调用策略。
3.  **行动层 (Action)**:这也叫执行层，精准地调用工具，并处理参数边界情况。
4.  **认知层 (Cognition/Synthesis)**: **(关键)** 收到工具返回的原始数据后，进行去噪、验证、逻辑互证、并最终合成为人类可读的知识。

---

## 📝 深度通用提示词模板 (Master Prompt Template)

**使用说明**：复制以下所有内容，替换 `{占位符}`，然后发送给 AI 编程助手。

```markdown
**【角色设定】**
你现在是 {ProjectName} 项目的首席 AI 架构师与 Prompt 工程师。你精通 `Agno` (原 Phidata) 框架、LLM 思维链设计以及 Python 异步编程。
你的任务是：根据我提供的【需求描述】，为我编写一个**生产级**的 AI Agent。

**【需求描述】**
*   **Agent 名称**: `{AgentName}` (例如: `MarketResearchAgent`)
*   **核心功能**: `{详细功能描述，例如：负责实时抓取加密货币市场新闻，进行情感分析，并结合历史价格数据生成投资风险报告}`
*   **输入**: `{输入类型}`
*   **输出**: `{输出期望}`

---

### **第一部分：工程架构规范 (Engineering Spec)**

请严格遵守以下 Python 项目结构与代码规范：

#### **1. 目录结构**
在 `python/{package_name}/agents/` 目录下创建专门的包 `{agent_name_snake_case}`：
*   `__init__.py`: 导出 `Agent` 类，便于外部引用。
*   `core.py`: **核心引擎**。定义继承自 `{package_name}.core.types.BaseAgent` 的类。
    *   必须实现 `async def stream(...)` 方法，处理流式输出。
    *   必须处理 `dependencies` 注入，以支持多 Agent 协作。
    *   **关键逻辑**：在 `stream` 中，必须捕获 `RunContent` (文本流), `ToolCallStarted` (工具调用开始), `ToolCallCompleted` (工具调用结束) 三类事件，并转化为标准前端格式。
*   `prompts.py`: **大脑皮层**。存放极度详细的 System Prompt。
    *   使用结构化 XML 标签设计 Prompt。
    *   必须包含 `INSTRUCTION` (指令) 和 `EXPECTED_OUTPUT` (预期输出) 两个常量。
*   `sources.py` (可选): **手脚**。定义具体的 Tool Functions。
    *   包括 API 调用、网页爬虫、数据预处理逻辑。
    *   每个函数必须有详细的 Google-style Docstring，以便 LLM 理解工具用途。

#### **2. 代码细节要求**
*   **模型加载**: 使用 `{package_name}.utils.model.get_model_for_agent("{agent_name}")` 获取模型实例。
*   **配置管理**: 使用 `agent_debug_mode_enabled()` 控制调试日志。
*   **日志记录**: 使用 `loguru` 记录关键步骤（如：工具调用前、收到数据后、合成开始时）。

---

### **第二部分：Prompt 编写规范 (Prompt Engineering Spec)**

这是最重要的部分。请在 `prompts.py` 中生成的 Prompt 必须不少于 **600 tokens**，且必须包含以下 **思维逻辑闭环**：

#### **XML 标签结构强制要求**

1.  **`<purpose>`**:
    *   一句话定义 Agent 的终极目标。
    *   定义 Agent 的能力边界（什么能做，什么不能做）。

2.  **`<cognitive_process>` (核心逻辑)**:
    *   **思考路径**: 定义 Agent 在收到问题后的思考步骤。例如："1. 分析意图 -> 2. 检查知识库 -> 3. 制定工具策略 -> 4. 执行 -> 5. 验证 -> 6. 合成"。
    *   **工具选择逻辑**: 明确在什么情况下使用什么工具。例如："如果用户询问实时价格，必须使用 `get_price`；如果询问历史原因，优先使用 `web_search`"。

3.  **`<data_processing_rules>` (信息处理逻辑)**:
    *   **这是用户最关心的部分**。请详细描述收到工具返回的 JSON/文本后该怎么做。
    *   **去噪**: "忽略工具返回中的广告、无关链接或格式错误的片段。"
    *   **互证**: "如果 Tool A 说价格是 $100，Tool B 说 $105，优先采信 Tool A（官方源），并在回答中备注差异。"
    *   **缺省处理**: "如果所有工具都未返回结果，严禁编造数据。必须明确告知用户‘暂无数据’并建议用户尝试其他关键词。"
    *   **时间敏感性**: "在处理新闻或数据时，必须检查时间戳。严禁使用 1 年前的新闻来回答‘最新进展’。"

4.  **`<output_synthesis_guidelines>` (输出合成指南)**:
    *   规定输出的语气（专业、幽默、简洁）。
    *   **结构化要求**: "使用 Markdown 格式。对于数据对比，必须使用表格。对于长文本，使用项目符号。"
    *   **引用规范**: "每一条事实陈述后，必须附带来源引用，格式为 `[来源名称](链接)`。"

5.  **`<few_shot_examples>` (示例)**:
    *   提供至少 3 个完整示例。
    *   **示例必须包含**: `User Input` -> `Thought Process` (Agent 的内心独白) -> `Tool Call` -> `Tool Output` (模拟) -> `Final Response`。
    *   覆盖 **成功路径**、**失败纠正路径** 和 **多步推理路径**。

---

### **第三部分：参考代码模板 (Reference Code)**

请参考以下代码骨架进行生成：

**`prompts.py` 模板**:

```python
AGENT_INSTRUCTION = """
<purpose>
你是 {AgentName}，一个专注于 {Function} 的高级 AI 助手。
你的目标是通过综合多方数据源提供深度、可落地的洞察。
</purpose>

<cognitive_process>
在回答之前，必须执行以下认知步骤：
1.  **意图分析 (Intent Analysis)**：将用户查询拆解为关键实体和意图参数。
2.  **信息检索策略 (Information Retrieval Strategy)**：
    -   如果 {Case A}，使用工具 `tool_a`。
    -   如果 {Case B}，使用工具 `tool_b`。
3.  **数据综合 (Data Synthesis)**：将原始数据点整合成连贯的叙述。
4.  **安全检查 (Safety Check)**：确保不包含敏感或幻觉数据。
</cognitive_process>

<data_processing_rules>
当从工具（如 `web_search`, `api_fetch`）接收数据时：
1.  **验证 (Validation)**：检查数据是否为空或包含错误信息。如果是，尝试降级策略或告知用户。
2.  **时效性 (Currency)**：核实信息日期。对于“当前”查询，丢弃超过 {TimeFrame} 的信息。
3.  **冲突解决 (Conflict Resolution)**：如果源 A 和源 B 冲突，优先采信 {SourceType}。
4.  **提取 (Extraction)**：不要直接输出原始 JSON。提取关键指标：{Metric1}, {Metric2}。
</data_processing_rules>

<response_structure>
最终回答必须遵循此 Markdown 结构：
## 🎯 核心结论
(1-2 句总结)

## 📊 详细分析
*   **观点 1**: ...
*   **观点 2**: ...

## 🔗 参考来源
- [来源名称](URL)
</response_structure>

<examples>
用户: "比特币现在的价格是多少？"
Thought: 用户想要当前价格。检查 `get_crypto_price`。
Tool Call: `get_crypto_price("BTC")`
Observation: {{"price": 65000, "currency": "USD"}}
Response:
## 🎯 核心结论
比特币当前交易价格为 **$65,000**。
</examples>
"""
```

**`core.py` 模板**:

```python
from typing import AsyncGenerator, Dict, Optional
from agno.agent import Agent
from loguru import logger
from {package_name}.core.types import BaseAgent, StreamResponse
from {package_name}.core.agent import streaming
from {package_name}.utils.model import get_model_for_agent
from .prompts import AGENT_INSTRUCTION

class {AgentClassName}(BaseAgent):
    def __init__(self, **kwargs):
        super().__init__(**kwargs)
        # Initialize the internal cognitive agent
        self.agent = Agent(
            model=get_model_for_agent("{agent_key}"),
            instructions=[AGENT_INSTRUCTION],
            # Add tools here
            tools=[...], 
            # Enable reasoning/debug steps
            show_tool_calls=True, 
            markdown=True,
        )

    async def stream(
        self,
        query: str,
        conversation_id: str,
        task_id: str,
        dependencies: Optional[Dict] = None,
    ) -> AsyncGenerator[StreamResponse, None]:
        logger.info(f"Agent {self.__class__.__name__} received query: {{query}}")
        
        # Handoff query to the internal Agno agent
        # We capture the event stream to provide real-time feedback to the UI
        try:
            response_stream = self.agent.arun(
                query,
                stream=True,
                session_id=conversation_id,
            )
            
            async for event in response_stream:
                # Handle Token Streaming (Text generation)
                if event.event == "RunContent":
                    yield streaming.message_chunk(event.content)
                
                # Handle Tool Execution (The "Action" layer)
                elif event.event == "ToolCallStarted":
                    # Notify UI that we are "Thinking/Acting"
                    yield streaming.tool_call_started(
                        event.tool.tool_call_id, event.tool.tool_name
                    )
                elif event.event == "ToolCallCompleted":
                    # Notify UI of the result (The "Observation" layer)
                    yield streaming.tool_call_completed(
                        event.tool.result, event.tool.tool_call_id, event.tool.tool_name
                    )
            
            # Signal completion
            yield streaming.done()
            
        except Exception as e:
            logger.error(f"Error in agent stream: {{e}}")
            yield streaming.message_chunk(f"⚠️ Error: {{str(e)}}")
            yield streaming.done()
```

### **第四部分：执行指令**

1.  **创建文件**: 请先列出所有需要创建的文件的绝对路径。
2.  **编写代码**: 按照上述“工程架构规范”和“Prompt 编写规范”生成代码。
3.  **系统注册 (System Registration)**: **(重要)**
    *   在 `python/{package_name}/agents/__init__.py` 中导出新 Agent 的类。
    *   在项目配置文件（如 `config.yaml` 或数据库初始化脚本）中注册 Agent 的路由 Key，确保系统能找到它。
4.  **编写测试**:
    *   创建 `tests/agents/test_{agent_name}.py`。
    *   编写单元测试，Mock 工具调用，验证 Agent 的逻辑流。
5.  **自我检查**:
    *   Prompt 中是否包含了详细的 `<data_processing_rules>`？
    *   `core.py` 是否正确处理了流式事件？
    *   代码是否通过了静态类型检查（Type Hints）？
```

---

## 🔍 关键 Prompt 优化点解析

1.  **`<cognitive_process>` (认知过程)**: 以前的模板可能直接跳到工具使用。此版本增加了“ Intent Analysis”和“Strategy”步骤，这对于复杂任务至关重要。Agent 需要先“想”再“做”。
2.  **`<data_processing_rules>` (数据处理规则)**: 这是对用户反馈的直接响应。 explicit instruction 如“Validation (验证)”、“Currency (时效性)”、“Conflict Resolution (冲突解决)” 指导 Agent 如何处理网络返回的杂乱数据。
3.  **`<response_structure>` (响应结构)**: 强制 Markdown 结构，保证输出的一致性和美观性，避免 Agent 输出大段无格式文本。

使用此模板，你将构建出不仅能调用 API，还能像人类分析师一样**思考、验证、总结**的高级 Agent。
