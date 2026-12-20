# Permission Management

## 1. What is Permission Management?

Permission management is the process of defining, assigning, controlling, and reviewing what users, applications, services, and AI agents are allowed to access or perform.

It determines:
- Who can access a resource?
- What actions can they perform?
- Which resources can they access?
- Under what conditions can access be granted?

### Example

Consider an AWS production environment.

Different teams require different permissions:

| User / Team | Required Permission |
|---|---|
| Developer | Read application logs |
| DevOps Engineer | Deploy applications |
| Security Team | Review IAM policies |
| Database Administrator | Manage databases |
| AI Agent | Read infrastructure configurations |

Every identity should receive permissions based on its responsibilities.

## 2. Authentication vs Authorization

These are two important concepts in permission management.

### Authentication

Authentication verifies the identity of a user or application.

Example:
- Username and password.
- Multi-factor authentication (MFA).
- API keys.
- Certificates.
- OAuth authentication flows.

Question: Who are you?

### Authorization

Authorization determines what an authenticated identity is allowed to do.

Example:
- Read S3 objects.
- Deploy applications.
- Create Kubernetes resources.
- Modify cloud infrastructure.

Question: What are you allowed to do?

### Comparison

| Authentication | Authorization |
|---|---|
| Verifies identity | Determines permissions |
| Happens before access is granted | Determines permitted actions |
| Example: Login with MFA | Example: Read-only access |
| Who are you? | What can you do? |

## 3. Common Permission Management Models

### 3.1 Role-Based Access Control (RBAC)

RBAC assigns permissions based on organizational roles.

Example:

```text
Developer Role
  |
  |-- Read application logs
  |-- View Kubernetes pods
  |
DevOps Role
  |
  |-- Deploy applications
  |-- Manage infrastructure
  |
Admin Role
  |
  |-- Manage IAM
  |-- Manage cloud resources
```

Instead of assigning permissions individually to every employee, permissions are grouped into roles.

Commonly used in:
- AWS IAM
- Azure RBAC
- GCP IAM
- Kubernetes RBAC

### 3.2 Attribute-Based Access Control (ABAC)

ABAC grants access based on attributes associated with users, resources, actions, and environmental conditions.

Example:

Allow access when:

```text
User Department = DevOps
Resource Environment = Development
Action = Read
```

ABAC provides more flexible and dynamic authorization than basic role assignments.

### 3.3 Policy-Based Access Control

Policy-based access control uses defined policies to determine whether an operation is allowed or denied.

Example:

```text
Allow developers to access development resources.

Deny developers from modifying production resources.
```

Policies can consider identity, resource, action, and contextual conditions.

## 4. Permission Management in AWS

AWS uses IAM to manage permissions.

Important IAM components:

- Users: Identities for people or applications where appropriate.
- Groups: Collections of IAM users.
- Roles: Identities that provide temporary credentials when assumed.
- Policies: JSON documents defining permissions.

### Example: Read-Only S3 Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3: