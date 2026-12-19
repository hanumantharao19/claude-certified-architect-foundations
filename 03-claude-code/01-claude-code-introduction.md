# Introduction to Claude Code

## 1. What is Claude Code?

Claude Code is an AI-powered coding assistant developed by Anthropic.

It helps developers understand, write, debug, test, and modify code using natural language instructions.

It can work directly with a project's files, terminal commands, and development tools.

## 2. Key Capabilities

- **Code Generation:** Creates code based on requirements.
- **Code Understanding:** Explains existing code and project structure.
- **Debugging:** Identifies errors and suggests fixes.
- **Code Refactoring:** Improves existing code without changing its intended behaviour.
- **Test Generation:** Creates unit tests and helps run tests.
- **Git Integration:** Helps review changes, create commits, and work with Git.
- **Terminal Integration:** Can execute commands with appropriate permissions.

## 3. How Claude Code Works

Claude Code follows an interactive development process:

1. Developer provides a task using natural language.
2. Claude Code analyses the project and understands the request.
3. It identifies the files and tools required.
4. It proposes or performs code changes.
5. It can run tests or commands to validate the changes.
6. Developer reviews the results.

## 4. Practical DevOps Example

**Scenario: Fix a Terraform configuration issue**

Developer prompt:

```text
Review my Terraform project.
Identify any configuration errors.
Explain the issue and suggest a fix.
Do not modify files without my approval.
```

Claude Code can:

- Inspect Terraform files.
- Identify configuration problems.
- Explain the root cause.
- Suggest corrections.
- Help run `terraform fmt` and `terraform validate`.

The developer remains responsible for reviewing and approving infrastructure changes.

## 5. Claude Code vs Claude Chat

| Claude Chat | Claude Code |
|---|---|
| General AI conversation | AI coding assistant |
| Works mainly with provided context | Can work with project files |
| Provides code suggestions | Can edit files and run tools |
| Useful for explanations | Useful for development workflows |

## 6. Important Points for the Exam

- Claude Code is an agentic coding assistant.
- It can understand and work with an existing codebase.
- It uses tools to perform development tasks.
- It supports coding, debugging, testing, and Git workflows.
- Its actions can be controlled through permissions and user approval.
- Developers should review AI-generated changes before merging or deploying them.


