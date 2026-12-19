# Human-in-the-Loop

## What is Human-in-the-Loop?

Human-in-the-loop (HITL) means involving a human in an AI workflow to review, approve or reject important actions.

It provides control over sensitive or high-impact operations.

## Why is Human Approval Important?

AI agents can make incorrect decisions or misunderstand requests.

Human approval helps prevent unwanted actions and reduces operational risks.

## Common Use Cases

- Infrastructure deployment.
- Production database changes.
- IAM permission modifications.
- Financial transactions.
- Deleting cloud resources.
- Security policy changes.

## Basic Workflow

```text
      User Request
           |
           v
        AI Agent
           |
           v
     Prepare Action
           |
           v
     Human Approval
           |
      +----+----+
      |         |
    Approve   Reject
      |         |
      v         v
   Execute    Stop
      |
      v
   Result
```

## Real-Time DevOps Example

Suppose an AI agent identifies an incorrect Terraform configuration and prepares a fix.

1. Agent analyzes Terraform files.
2. Agent generates a proposed change.
3. Agent creates a pull request.
4. Engineer reviews the changes.
5. Engineer approves or rejects.
6. Pipeline applies the approved infrastructure changes.

## Important Exam Points

- HITL provides human oversight.
- Approval should happen before sensitive actions.
- High-impact operations need stronger controls.
- Rejected actions should not be executed.
- Approval decisions should be recorded.
- Human approval does not replace security controls.

## Quick Revision

Human-in-the-loop keeps humans involved in important AI decisions, especially when actions can affect production systems, security or business operations.