# AI Workflow Research

这份中文交互报告比较 6 个 Agent Harness 和 6 个工作流编排方案，重点是把它们接入自建 AI 工作流的工程投入。

下载 [index.html](index.html) 并用浏览器打开即可。筛选、工作量图表和组合预算计算器可离线使用，查看官方资料需要联网。

| 层级 | 开源 | 专有或托管 |
| --- | --- | --- |
| Agent Harness | Codex CLI、OpenCode、Pi Coding Agent、DeepSeek Harness (DSH) | Claude Code、GitHub Copilot CLI |
| 工作流编排 | Haystack、LangGraph、CrewAI | Amazon Bedrock Agents、Google Dialogflow CX、Microsoft Copilot Studio |

## 如何使用

1. 已有调度能力时，先比较执行层的启动方式、输出解析、会话恢复和工具权限。
2. 需要跨任务审批和分支恢复时，再比较编排层。可切换到统一 HTTP 接入条件。
3. 在组合预算中选择两层方案，扣除可复用的工程工作。

报告按每人日 8 小时估算。两组使用不同任务，适合组内比较。实际投入取决于运行环境、权限和可靠性要求。报告包含官方资料链接和验证计划，工时未经实测。
