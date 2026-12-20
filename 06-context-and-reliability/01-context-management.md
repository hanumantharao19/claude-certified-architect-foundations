# Context Management

## 1. What is Context Management?

Context management is the process of providing and maintaining relevant information so Claude can complete a task accurately.

Context may include:
- User instructions.
- Conversation history.
- Project documentation.
- Tool results.
- Relevant code and configuration files.

## 2. Why is Context Management Important?

- Improves response accuracy.
- Helps maintain task continuity.
- Reduces irrelevant information.
- Supports complex multi-step tasks.
- Helps agents make better decisions.

## 3. Context Window

A context window is the amount of information a model can process in a single request.

It includes input content and space needed for generated output.

**Important:** When context becomes too large, older or less relevant information may need to be removed or summarised.

## 4. Context Management Techniques

| Technique | Purpose |
|---|---|
| Summarization | Compress previous information |
| Context filtering | Keep only relevant information |
| Prompt caching | Reuse eligible repeated content |
| Retrieval | Fetch relevant information when needed |
| Context clearing | Remove unnecessary conversation content |

## 5. Practical DevOps Example

**Scenario:** Claude investigates a production issue.

Instead of providing all project files and logs, provide:

- Relevant application logs.
- Deployment configuration.
- Recent code changes.
- Error messages.
- Service dependencies.

This keeps the context focused and useful.

## 6. Best Practices

- Provide relevant information only.
- Break large tasks into smaller tasks.
- Summarise long conversations.
- Retrieve information when required.
- Avoid unnecessary logs and duplicate content.
- Keep important instructions available.