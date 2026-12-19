# Claude Code Configuration

## 1. What is Configuration?

Claude Code configuration controls how Claude Code behaves, which tools it can access, and what instructions it should follow.

## 2. Important Configuration Files

| File | Purpose |
|---|---|
| `CLAUDE.md` | Provides project instructions and coding guidelines |
| `.claude/settings.json` | Project-level configuration |
| `.claude/settings.local.json` | Local settings, generally not shared through Git |
| `~/.claude/settings.json` | User-level configuration |

## 3. CLAUDE.md

`CLAUDE.md` contains instructions that Claude Code reads to understand project-specific requirements.

Example:

```markdown
# Project Instructions

- Use Python 3.12.
- Follow PEP 8 coding standards.
- Write unit tests for new features.
- Never hardcode credentials.
- Do not modify production infrastructure without approval.
```

**Exam point:** Use `CLAUDE.md` to provide persistent project context and instructions.

## 4. Permissions

Claude Code uses permissions to control access to tools and actions.

Examples:

- Read files
- Edit files
- Execute terminal commands
- Access external resources

Important permission concepts:

- **Allow:** Permit an action.
- **Ask:** Request user approval.
- **Deny:** Block an action.

**Exam point:** Apply least-privilege permissions. Avoid giving unnecessary access to an agent.

## 5. Configuration Scope

- **User settings:** Apply across the user's projects.
- **Project settings:** Apply to a particular project.
- **Local settings:** Apply locally without sharing project-specific personal preferences.

## 6. Practical DevOps Example

Suppose Claude Code is working on a Terraform repository.

Add instructions in `CLAUDE.md`:

```markdown
- Use Terraform modules.
- Follow naming conventions.
- Never expose secrets.
- Run terraform fmt and terraform validate.
- Ask for approval before modifying production infrastructure.
```