# Least Privilege Principle

## 1. What is the Principle of Least Privilege?

The Principle of Least Privilege (PoLP) is a security concept where users, applications, services, and AI agents receive only the minimum permissions required to perform their assigned tasks.

The objective is to reduce security risks and prevent unauthorized access or accidental damage.

### Example

Imagine a DevOps engineer who needs to view logs from a production application.

Required permission:
- Read application logs.

Unnecessary permissions:
- Delete production resources.
- Modify IAM policies.
- Create administrator accounts.
- Delete databases.

Giving only read access follows the Principle of Least Privilege.

## 2. Why is Least Privilege Important?

Least privilege helps organizations:

1. Reduce the impact of security breaches.
2. Prevent unauthorized operations.
3. Protect sensitive information.
4. Reduce accidental infrastructure changes.
5. Limit the impact of compromised accounts.
6. Improve security compliance and auditing.

## 3. Least Privilege in Cloud Environments

Cloud platforms provide IAM (Identity and Access Management) to control access to resources.

### AWS Example

Suppose an application needs to read objects from an S3 bucket.

Instead of attaching AdministratorAccess, create a custom IAM policy.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::my-app-bucket/*"
    }
  ]
}
```

This policy allows the application to read objects from the specified bucket.

It does not grant permission to delete objects or modify the bucket.

### GCP Example

Suppose a Cloud Run application needs to read objects from Cloud Storage.

Assign the following IAM role:

```text
roles/storage.objectViewer
```

Avoid granting:

```text
roles/storage.admin
```

The first role provides read access to storage objects, whereas the second provides broader administrative permissions.

### Azure Example

Suppose an application needs to read files from Azure Blob Storage.

Assign:

```text
Storage Blob Data Reader
```

Avoid assigning:

```text
Storage Blob Data Owner
```

Use the narrowest appropriate scope, such as a specific storage container.

## 4. Least Privilege in Kubernetes

Kubernetes provides RBAC (Role-Based Access Control) to manage permissions.

Example:

A developer needs permission to view pods in a particular namespace.

Create a Role:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: development
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
```

Create a RoleBinding:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: pod-reader-binding
  namespace: development
subjects:
  - kind: User
    name: developer
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

Now the developer can view pods in the development namespace but cannot delete them or access other namespaces through this RoleBinding.

## 5. Least Privilege in AI Agent Architecture

Least privilege is especially important when building agentic AI applications.

An AI agent may interact with:
- Databases
- Cloud infrastructure
- APIs
- GitHub repositories
- File systems
- MCP servers
- External applications

Giving an AI agent unrestricted access can create serious security risks.

### Example: AI DevOps Agent

Imagine an AI agent responsible for analyzing Terraform infrastructure.

Required permissions:
- Read Terraform files.
- Read GitHub repository information.
- Analyze infrastructure configurations.
- Create pull requests in an approved repository.

Unnecessary permissions:
- Delete production infrastructure.
- Modify organization-wide IAM policies.
- Access unrelated repositories.
- Modify production databases.

The agent should receive only the permissions needed for its assigned responsibilities.

## 6. Least Privilege for MCP Servers and Tools

MCP (Model Context Protocol) allows AI applications to connect with external tools and data sources.

Example:

An AI assistant connects to a GitHub MCP server.

Possible capabilities:
- Read repository files.
- List pull requests.
- Create pull requests.
- Merge pull requests.
- Delete repositories.

Do not expose every capability automatically.

Instead:
1. Enable only the required tools.
2. Use restricted authentication tokens.
3. Limit repository access.
4. Validate tool arguments.
5. Require approval for sensitive actions.

Remember: Tool availability does not mean every tool should be authorized for every agent.

## 7. Best Practices

1. Follow least privilege for users, services, and AI agents.
2. Avoid using administrator permissions for normal application operations.
3. Use IAM roles instead of long-lived access keys wherever possible.
4. Scope permissions to specific resources.
5. Review permissions regularly.
6. Remove unused accounts and permissions.
7. Use separate identities for development, testing, and production.
8. Implement approval workflows for sensitive operations.
9. Monitor and audit privileged activities.
10. Apply temporary access where appropriate.

## 8. Real-World DevOps Scenario

Consider a CI/CD pipeline deploying infrastructure using GitHub Actions and Terraform.

A poor security approach:

```text
GitHub Actions
      |
      v
AWS AdministratorAccess
      |
      v
All AWS Resources
```

A better approach:

```text
GitHub Actions
      |
      v
OIDC Authentication
      |
      v
IAM Deployment Role
      |
      v
Restricted IAM Permissions
      |
      v
Approved Infrastructure Resources
```

Benefits:
- No need to store long-lived AWS credentials.
- Temporary credentials through OIDC.
- Restricted permissions for deployment.
- Reduced risk of credential misuse.

## 9. Key Takeaways

1. Least privilege means providing only the permissions required.
2. IAM controls access in cloud platforms.
3. Kubernetes uses RBAC for access control.
4. AI agents should not have unrestricted tool permissions.
5. MCP tools should expose only necessary capabilities.
6. Use separate permissions for development and production.
7. Regularly review and audit access permissions.