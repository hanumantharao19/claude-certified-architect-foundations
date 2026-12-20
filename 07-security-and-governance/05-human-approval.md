# Human Approval (Human-in-the-Loop)

## 1. What is Human Approval?

Human approval is a security mechanism where an AI system or agent must obtain confirmation from a human before executing specific actions.

It ensures that important decisions and high-impact operations are reviewed by authorized people.

This approach is commonly called Human-in-the-Loop (HITL).

### Example

Imagine an AI DevOps agent that can manage cloud infrastructure.

A user asks:

```text
Delete the unused EC2 instances from AWS.
```

The AI agent:
1. Analyzes the AWS environment.
2. Identifies potentially unused EC2 instances.
3. Prepares a deletion plan.
4. Requests human approval.
5. Executes the approved operation.
6. Records the operation in audit logs.

The agent should not automatically delete production resources without appropriate authorization.

## 2. Why is Human Approval Important?

Human approval helps organizations:

1. Prevent accidental infrastructure changes.
2. Reduce security risks.
3. Prevent unauthorized operations.
4. Maintain accountability.
5. Improve decision-making.
6. Control sensitive business operations.
7. Reduce the impact of prompt injection attacks.

## 3. Human-in-the-Loop vs Human-on-the-Loop

These are two common human oversight approaches.

### 3.1 Human-in-the-Loop (HITL)

A human must review and approve an action before the AI system proceeds.

Example:

```text
AI Agent
   |
   v
Prepare Terraform Plan
   |
   v
Request Human Approval
   |
   v
Human Reviews Plan
   |
   v
Approved?
   |
   +---- Yes ----> Execute Terraform Apply
   |
   +---- No -----> Stop Execution
```

Typical use cases:
- Production deployments.
- Financial transactions.
- Deleting cloud resources.
- Changing IAM permissions.
- Sending sensitive external communications.

### 3.2 Human-on-the-Loop (HOTL)

The AI system performs operations autonomously while humans monitor its activities and can intervene when necessary.

Example:

```text
AI Monitoring Agent
       |
       v
Monitor Production Systems
       |
       v
Detect Anomalies
       |
       v
Perform Approved Remediation
       |
       v
Human Monitors Activities
       |
       v
Intervene When Required
```

Typical use cases:
- Automated monitoring.
- Alert classification.
- Log analysis.
- Low-risk incident remediation.

### Comparison

| Human-in-the-Loop | Human-on-the-Loop |
|---|---|
| Approval required before specified actions | Human supervises ongoing operations |
| Human actively participates in execution | AI operates within predefined boundaries |
| Suitable for high-risk actions | Suitable for controlled automation |
| Example: Production Terraform apply | Example: Automated alert classification |

## 4. Human Approval in Agentic AI Architecture

Agentic AI systems can plan, reason, call tools, and execute multi-step workflows.

When an agent has access to external tools, approval mechanisms become important.

Example AI DevOps Agent:

```text
User Request
     |
     v
AI Agent
     |
     v
Understand the Request
     |
     v
Plan the Operation
     |
     v
Check Risk and Permissions
     |
     v
Human Approval Required?
     |
     +---- No ----> Execute Allowed Action
     |
     +---- Yes ---> Request Approval
                       |
                  +----+----+
                  |         |
                Approve    Reject
                  |         |
                  v         v
              Execute      Stop
                  |
                  v
              Audit Logs
```

The approval decision should be enforced by the application, not merely requested through a conversational prompt.

## 5. Real-World DevOps Example: Terraform Deployment

Imagine an AI agent connected to a GitHub repository and AWS infrastructure.

The agent can:
- Analyze Terraform configurations.
- Generate Terraform code.
- Create pull requests.
- Run Terraform plan.
- Deploy infrastructure.

A secure workflow:

### Step 1: User Request

```text
Create a new S3 bucket for the payment application.
```

### Step 2: AI Agent Generates Terraform

```hcl
resource "aws_s3_bucket" "payment" {
  bucket = "payment-application-storage"
}
```

### Step 3: AI Agent Creates a Pull Request

The agent creates a PR containing the Terraform configuration.

### Step 4: CI/CD Runs Terraform Plan

```bash
terraform init
terraform validate
terraform plan
```

### Step 5: Human Reviews the Changes

The DevOps engineer reviews:
- Resources being created.
- Resources being modified.
- Resources being destroyed.
- IAM permissions.
- Security configurations.
- Estimated cost impact.

### Step 6: Approval and Deployment

After approval, the protected deployment workflow executes:

```bash
terraform apply
```

Important: Approval should be enforced through protected CI/CD environments or equivalent authorization controls. A comment or approval message to the AI agent alone is not sufficient.

## 6. Human Approval for MCP Tools

MCP allows AI applications to connect with external tools and services.

An AI agent may use tools to:
- Send emails.
- Create GitHub pull requests.
- Modify cloud resources.
- Query databases.
- Execute workflows.

Not every tool operation requires the same approval level.

Example:

| AI Agent Action | Approval Requirement |
|---|---|
| Read GitHub repository | Usually not required |
| Analyze application logs | Usually not required |
| Create development PR | Policy dependent |
| Merge production PR | Approval recommended |
| Delete production database | Explicit approval required |
| Modify production IAM | Explicit approval required |

Approval requirements should be based on risk, authorization, and organizational policy.

## 7. Risk-Based Approval Model

Not all AI operations have the same risk.

Organizations can classify operations into three categories.

### Low Risk

Examples:
- Summarizing documents.
- Reading logs.
- Generating reports.
- Analyzing Terraform files.

Action: Allow within authorized permissions.

### Medium Risk

Examples:
- Creating pull requests.
- Restarting development services.
- Updating application configuration.

Action: Apply policy checks and approval where required.

### High Risk

Examples:
- Deleting production resources.
- Modifying IAM policies.
- Changing firewall rules.
- Accessing sensitive customer data.
- Executing financial transactions.

Action: Require explicit authorization and human approval, or prohibit the action entirely.

## 8. Best Practices for Human Approval

1. Require approval for high-impact operations.
2. Clearly display the action being approved.
3. Show the resources affected by the operation.
4. Include the expected impact and risks.
5. Authenticate the approving person.
6. Verify that the approver has the required permissions.
7. Prevent unauthorized approval requests.
8. Record approval and rejection events.
9. Implement approval timeouts.
10. Prevent the agent from bypassing approval controls.
11. Revalidate permissions and action parameters after approval.
12. Use separation of duties for sensitive production operations.

## 9. Audit and Accountability

Every important approval should be recorded.

Example audit record:

```json
{
  "request_id": "REQ-1001",
  "requested_by": "ai-devops-agent",
  "action": "terraform-apply",
  "environment": "production",
  "resource": "payment-infrastructure",
  "approved_by": "devops-manager",
  "status": "approved",
  "timestamp": "2026-12-20T10:00:00Z"
}
```

Audit records help organizations answer:
- Who requested the operation?
- What did the AI agent propose?
- Who approved it?
- What was executed?
- When was it executed?
- What was the result?

## 10. Human Approval in Claude-Based Applications

When building applications using Claude and tool integrations, developers should design approval mechanisms around sensitive tool calls.

For example:
- Claude analyzes a Terraform configuration.
- Claude proposes infrastructure changes.
- The application identifies a high-risk operation.
- The application pauses execution.
- A human reviews and approves the operation.
- The application authorizes the tool call.
- The result is recorded.

Important architecture principle:

**The model can recommend an action, but the application must enforce whether that action is authorized.**

## 11. Key Takeaways

1. Human approval provides oversight for AI-generated actions.
2. HITL requires human involvement before specified actions.
3. HOTL allows AI operations under human supervision.
4. High-risk infrastructure changes should require explicit approval.
5. MCP tool execution should follow permission and approval policies.
6. Approval decisions must be enforced outside the model.
7. Every sensitive operation should have an audit trail.
8. Approval should be based on risk and business requirements.