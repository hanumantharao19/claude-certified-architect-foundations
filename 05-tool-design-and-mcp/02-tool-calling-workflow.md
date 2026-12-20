# Tool Calling Workflow

## 1. What is Tool Calling?

Tool calling allows Claude to request an external tool to perform a specific task, such as querying a database, checking Kubernetes resources, or calling an API.

Claude does not execute the tool by itself. The application executes the requested tool and returns its result.

## 2. Tool Calling Workflow

1. **User Request:** User asks Claude to perform a task.
2. **Tool Selection:** Claude identifies the appropriate tool.
3. **Tool Call:** Claude generates the tool name and input parameters.
4. **Execution:** Application executes the tool.
5. **Tool Result:** Application returns the result to Claude.
6. **Final Response:** Claude interprets the result and responds.

## 3. Practical DevOps Example

**Scenario:** Check Kubernetes pod status.

User prompt:

```text
Check all pods in the cluster and identify unhealthy pods.
```

Tool call:

```json
{
  "name": "get_pods",
  "input": {
    "namespace": "default"
  }
}
```

Tool result:

```json
{
  "pods": [
    {
      "name": "payment-api",
      "status": "Running"
    },
    {
      "name": "order-api",
      "status": "CrashLoopBackOff"
    }
  ]
}
```

Claude analyses the result and reports that `order-api` needs investigation.

## 4. Important Concepts

- **Tool selection:** Claude chooses a suitable tool.
- **Input parameters:** Values required by the tool.
- **Tool execution:** Application or runtime performs the action.
- **Tool result:** Output returned to Claude.
- **Multi-step tool use:** Claude may call multiple tools to complete a task.

## 5. Best Practices

- Use clear tool descriptions.
- Define input parameters using schemas.
- Validate tool inputs.
- Handle execution errors.
- Apply appropriate permissions.
- Require approval for risky operations.