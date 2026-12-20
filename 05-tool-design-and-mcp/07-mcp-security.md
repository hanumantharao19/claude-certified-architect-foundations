# MCP Security

## 1. Why is MCP Security Important?

MCP connects AI applications with external systems, tools, and data.

Incorrect permissions or insecure integrations can expose sensitive information or cause unwanted actions.

## 2. Important Security Practices

### 1. Authentication
Verify the identity of clients and users accessing MCP servers.

### 2. Authorization
Allow only approved users and applications to access specific tools and resources.

### 3. Least Privilege
Give MCP servers and tools only the permissions required for their tasks.

### 4. Input Validation
Validate tool inputs to prevent malicious or unexpected requests.

### 5. Protect Sensitive Data
- Never expose API keys or passwords.
- Use secure secret management.
- Avoid logging sensitive information.

### 6. Human Approval
Require approval before performing high-impact operations.

## 3. Common Security Risks

| Risk | Prevention |
|---|---|
| Unauthorized access | Authentication and authorization |
| Secret exposure | Secure secret management |
| Prompt injection | Treat external content as untrusted |
| Dangerous tool execution | Permission controls and approval |
| Data leakage | Restrict access to sensitive data |

## 4. Practical DevOps Example

**Scenario:** Claude uses an MCP server to manage Kubernetes.

Security requirements:

- Allow read-only access for pod inspection.
- Restrict deployment modification permissions.
- Never expose Kubernetes credentials.
- Require approval before deleting resources.
- Log important operations.

**Important:** Do not give an AI agent unrestricted production cluster access.

## 5. Exam Best Practices

- Apply least-privilege access.
- Authenticate and authorize connections.
- Validate all tool inputs.
- Treat tool outputs and external content as untrusted.
- Protect credentials and sensitive data.
- Monitor and audit tool operations.
- Require human approval for destructive actions.