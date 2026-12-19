# Claude Code Tools

## 1. What are Tools?

Tools allow Claude Code to interact with the external environment and perform actions instead of only generating text.

For example, Claude Code can read files, edit code, execute commands, and search project content.

## 2. Common Tools

| Tool | Purpose |
|---|---|
| Read | Read file contents |
| Write | Create or overwrite files |
| Edit | Modify existing files |
| Bash | Execute terminal commands |
| Glob | Find files using patterns |
| Grep | Search text inside files |

## 3. How Tool Usage Works

Claude Code follows a tool-use cycle:

1. Understand the user's request.
2. Select an appropriate tool.
3. Request or perform the tool action based on permissions.
4. Receive the tool result.
5. Analyse the result.
6. Continue the task or provide the final answer.

## 4. Practical DevOps Example

**Scenario: Analyse a Kubernetes project**

Developer prompt:

```text
Inspect my Kubernetes project.
Find all deployment YAML files.
Check container image names and resource limits.
Report any issues without modifying files.
```

Claude Code can use:

- **Glob:** Find YAML files.
- **Read:** Read deployment configurations.
- **Grep:** Search for image names or resource settings.
- **Bash:** Run validation commands when permitted.

## 5. Important Exam Concepts

- Tools extend an agent's capabilities.
- Tool selection should match the task.
- Tool results provide information for the next reasoning step.
- Permissions control tool access.
- Use least-privilege access.
- Validate tool results before taking further action.
- Human approval is important for sensitive operations.