# Claude Code Workflows

## 1. What is a Workflow?

A workflow is a sequence of steps used to complete a development task.

Claude Code can understand a task, inspect files, use tools, make changes, and verify the results.

## 2. Common Claude Code Workflows

### 1. Code Development
- Understand the requirement.
- Analyse existing code.
- Generate or modify code.
- Run tests.
- Review changes.

### 2. Debugging
- Identify the error.
- Analyse relevant files and logs.
- Find the root cause.
- Suggest or implement a fix.
- Run tests to verify.

### 3. Code Review
- Analyse code changes.
- Identify bugs and security risks.
- Check coding standards.
- Suggest improvements.

### 4. Git Workflow
- Review modified files.
- Explain the changes.
- Prepare a commit message.
- Help create a pull request.

## 3. Practical DevOps Workflow

**Scenario: Terraform code review**

Prompt:

```text
Review my Terraform changes.
Check for security issues and configuration errors.
Run terraform fmt and terraform validate.
Do not apply infrastructure changes.
```

Claude Code can inspect Terraform files, identify problems, and help validate the configuration.

**Important:** Reviewing or validating Terraform is different from running `terraform apply`.

## 4. Effective Workflow Practices

- Give Claude Code clear and specific instructions.
- Provide project context using `CLAUDE.md`.
- Break complex tasks into smaller steps.
- Use appropriate tool permissions.
- Review generated code and command results.
- Require human approval for high-impact operations.

## Quick Exam Revision

1. Claude Code supports development, debugging, testing, and code review workflows.
2. It can inspect files and use tools to complete tasks.
3. Clear instructions improve results.
4. Break complex tasks into smaller steps.
5. Validate changes before accepting them.
6. Do not blindly trust AI-generated code.
7. Keep human approval for risky production operations.