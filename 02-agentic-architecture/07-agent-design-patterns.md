# Agent Design Patterns

## Introduction

Agent design patterns are reusable approaches for building AI agents.

They help developers design systems that are easier to manage, scale and maintain.

## Important Agent Design Patterns

### 1. Prompt Chaining

Break a complex task into smaller steps.

Example:
- First analyze Terraform code.
- Then identify security issues.
- Finally generate a report.

### 2. Routing

Select the appropriate agent or tool based on the request.

Example:
- AWS issue → AWS Agent.
- GCP issue → GCP Agent.

### 3. Parallelization

Execute independent tasks simultaneously.

Example:
- Check IAM permissions.
- Review network configuration.
- Analyze compute resources.

### 4. Orchestrator-Worker

A central orchestrator divides work between specialized workers and combines their results.

### 5. Evaluator-Optimizer

One agent generates an output and another evaluates it. Feedback is used to improve the result.

### 6. Tool-Using Agent

An agent uses external tools to retrieve information or perform actions.

Example:
- Read Kubernetes pod status.
- Retrieve application logs.
- Analyze the failure.

## Important Design Considerations

- Keep agent responsibilities clear.
- Select the simplest suitable architecture.
- Control tool permissions.
- Set execution and retry limits.
- Handle failures safely.
- Monitor agent behaviour.
- Use human approval for sensitive operations.

## Important Exam Points

| Pattern | Main Purpose |
|---|---|
| Prompt Chaining | Break tasks into steps |
| Routing | Select the appropriate path |
| Parallelization | Execute independent tasks together |
| Orchestrator-Worker | Delegate tasks to workers |
| Evaluator-Optimizer | Improve output through feedback |
| Tool-Using Agent | Interact with external systems |

## Quick Revision

Choose an agent design pattern based on task requirements. Avoid adding unnecessary agents or complexity when a simple workflow can solve the problem.