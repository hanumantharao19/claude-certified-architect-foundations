# MCP Tools, Resources, and Prompts

MCP servers expose three core capabilities: **Tools, Resources, and Prompts**.

## 1. Tools – Actions

Tools allow an AI application to perform operations on external systems.

Examples:
- Restart a Kubernetes deployment.
- Query a database.
- Create a GitHub issue.
- Retrieve cloud resource information.

**Exam point:** Tools are generally model-controlled actions, subject to application permissions and user approval policies.

## 2. Resources – Data

Resources provide contextual information to an AI application.

Examples:
- Kubernetes configuration.
- Application logs.
- Database records.
- Project documentation.

**Exam point:** Resources provide data; they do not represent actions to execute.

## 3. Prompts – Reusable Instructions

Prompts provide predefined templates that users can use for common tasks.

Examples:
- Kubernetes troubleshooting template.
- Terraform code review template.
- Incident analysis template.

**Exam point:** Prompts help standardise reusable instructions.

## 4. Comparison

| Feature | Purpose | Example |
|---|---|---|
| Tools | Perform actions | Restart a pod |
| Resources | Provide data | Read pod logs |
| Prompts | Reusable instructions | Troubleshooting template |

## 5. Practical DevOps Example

**Scenario:** Claude investigates a Kubernetes issue using an MCP server.

- **Resource:** Provides pod logs and deployment configuration.
- **Tool:** Retrieves pod status or performs an approved operation.
- **Prompt:** Provides a standard troubleshooting workflow.