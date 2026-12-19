# Prompt Engineering Basics

## 1. What is Prompt Engineering?

Prompt engineering is the process of writing clear instructions to get accurate and useful responses from an AI model like Claude.

**Goal:** Improve response quality by providing clear instructions and sufficient context.

## 2. Key Elements of a Good Prompt

1. **Role:** Define who Claude should act as.
2. **Context:** Provide relevant background information.
3. **Task:** Clearly explain what needs to be done.
4. **Constraints:** Mention limitations and rules.
5. **Output Format:** Specify the expected response format.

## 3. Example: Poor vs Good Prompt

**Poor Prompt:**

```text
Fix my Terraform code.
```

**Good Prompt:**

```text
Act as a Senior DevOps Engineer.

Review my Terraform project.
Identify configuration and security issues.
Do not modify any files.
Provide findings in a table with severity and recommended fixes.
```

The second prompt provides role, context, task, constraints, and output format.

## 4. Important Prompting Techniques

| Technique | Meaning |
|---|---|
| Zero-shot | Ask a task without examples |
| Few-shot | Provide examples to guide the response |
| Role prompting | Assign a specific role |
| Chain-of-thought prompting | Ask for structured reasoning or explanations |
| Structured prompting | Organise instructions into clear sections |

**Note:** For complex tasks, ask Claude to provide a concise explanation or a step-by-step plan. Do not assume private internal reasoning will be exposed.

## 5. Best Practices

- Be specific and clear.
- Provide relevant context.
- Break complex tasks into smaller tasks.
- Give examples when necessary.
- Define expected output format.
- Mention constraints and safety requirements.
- Review the response before using it