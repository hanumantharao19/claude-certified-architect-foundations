# Context Compaction

## 1. What is Context Compaction?

Context compaction is the process of reducing conversation history while preserving important information.

It helps an AI agent continue long-running tasks without carrying the entire conversation history.

## 2. Why is Compaction Needed?

- Context windows have limits.
- Long conversations consume tokens.
- Unnecessary information increases processing cost.
- Important task details must be retained.

## 3. How Does It Work?

1. Agent works on a task and builds conversation history.
2. Context grows over multiple interactions.
3. Older or less relevant information is summarised.
4. Important decisions, results, and pending tasks are retained.
5. Agent continues using the compacted context.

## 4. Practical DevOps Example

**Scenario:** Claude is troubleshooting a Kubernetes production issue.

The conversation contains:
- Application logs.
- Kubernetes events.
- Previous troubleshooting steps.
- Root cause findings.
- Pending actions.

Instead of retaining every log and message, compaction preserves:

```text
Issue: Payment API pod is restarting.

Findings:
- Application configuration is incorrect.
- Deployment configuration was reviewed.
- Root cause identified.

Pending:
- Correct the configuration.
- Validate the deployment.
```

Claude can continue troubleshooting using this summary.

## 5. Context Compaction vs Summarization

| Context Compaction | Summarization |
|---|---|
| Manages growing context | Shortens information |
| Preserves important task state | Captures key points |
| Supports long-running tasks | Helps understand content quickly |
