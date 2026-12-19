# System Prompts

## 1. What is a System Prompt?

A system prompt provides instructions that guide how an AI model should behave throughout a conversation or task.

It defines the model's role, responsibilities, rules, and limitations.

## 2. What Does a System Prompt Define?

- **Role:** Who should the AI act as?
- **Behaviour:** How should it respond?
- **Rules:** What must it follow?
- **Constraints:** What should it avoid?
- **Output:** What response format should it use?

## 3. Practical DevOps Example

**Scenario:** Build a DevOps troubleshooting assistant.

System prompt:

```text
You are a Senior DevOps Engineer.

Your responsibilities:
- Analyse Kubernetes issues.
- Review Terraform configurations.
- Help troubleshoot CI/CD pipelines.
- Follow security best practices.
- Never expose credentials.
- Never make production changes without approval.

Provide practical solutions with clear explanations.
```

This guides Claude's behaviour across DevOps troubleshooting tasks.

## 4. System Prompt vs User Prompt

| System Prompt | User Prompt |
|---|---|
| Defines overall behaviour | Defines the immediate task |
| Sets rules and constraints | Provides task-specific instructions |
| Guides the assistant | Requests an action or answer |

**Example:**

- System: You are a Kubernetes troubleshooting assistant.
- User: Find why my pod is in CrashLoopBackOff.

## 5. Best Practices

- Keep instructions clear and specific.
- Define the role and expected behaviour.
- Include security constraints.
- Specify output format.
- Avoid conflicting instructions.
- Do not depend on prompts alone for security; enforce permissions and access controls separately.