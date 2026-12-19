# Single-Agent Architecture

## What is a Single Agent?

A single-agent architecture uses one AI agent to understand a request, make decisions, use tools and complete a task.

The agent handles the complete workflow using its available capabilities.

## Architecture Components

1. **LLM:** Understands requests and decides the next action.
2. **Instructions:** Define the agent's role and behaviour.
3. **Tools:** Allow the agent to interact with external systems.
4. **Context:** Provides relevant information.
5. **Execution Loop:** Manages repeated model and tool interactions.

## Basic Architecture

```text
       User Request
             |
             v
        AI Agent
             |
             v
            LLM
             |
       Select Tool
             |
             v
       External Tool
             |
       Tool Result
             |
             v
        AI Agent
             |
             v
       Final Response
```

## Real-Time DevOps Example

Build a single AI agent for Terraform troubleshooting.

The agent can:

- Read Terraform files.
- Analyze plan output.
- Identify configuration issues.
- Suggest corrections.
- Explain the impact of changes.

Before applying infrastructure changes, it should request human approval.

## Advantages

- Simple architecture.
- Easier to develop and maintain.
- Centralized decision-making.
- Suitable for focused tasks.

## Limitations

- Complex tasks can overload one agent.
- Large context can become difficult to manage.
- One agent may not handle every specialized task efficiently.

## Important Exam Points

- One agent manages the task.
- The agent can use multiple tools.
- Tool results can influence the next action.
- Single-agent architecture is suitable for focused tasks.
- Use clear instructions and controlled permissions.

## Quick Revision

A single-agent system uses one LLM-powered agent with instructions, context and tools to complete a task.