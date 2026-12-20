# Tool Use Fundamentals

## 1. What is Tool Use?

Tool use allows Claude to interact with external systems and perform actions beyond generating text.

Examples:
- Read files.
- Execute commands.
- Query databases.
- Call APIs.
- Retrieve monitoring information.

## 2. How Tool Use Works

1. User provides a request.
2. Claude identifies the required tool.
3. Claude generates a tool call with the required inputs.
4. The application executes the tool.
5. Tool results are returned to Claude.
6. Claude analyses the results and responds.

**Important:** Claude requests tool execution; the application or tool environment performs it.

## 3. Practical DevOps Example

**Scenario:** Check Kubernetes pod health.

User prompt:

```text
Check the health of pods in my Kubernetes cluster.
Identify pods that are not running.
```

Claude may select a Kubernetes tool or request a terminal command such as:

```bash
kubectl get pods -A
```

It analyses the result and reports unhealthy pods.

## 4. Important Tool Concepts

| Concept | Meaning |
|---|---|
| Tool | Performs a specific action |
| Tool name | Identifies the tool |
| Tool description | Explains what the tool does |
| Input schema | Defines required parameters |
| Tool result | Output returned after execution |

## 5. Best Practices

- Give tools clear names and descriptions.
- Define valid input parameters.
- Return useful and structured results.
- Apply least-privilege permissions.
- Validate inputs and handle errors.
- Require approval for sensitive actions.