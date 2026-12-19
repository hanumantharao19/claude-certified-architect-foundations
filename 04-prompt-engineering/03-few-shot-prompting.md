# Few-Shot Prompting

## 1. What is Few-Shot Prompting?

Few-shot prompting means providing a few examples in the prompt so Claude can understand the expected response pattern.

It helps the model produce more consistent outputs.

## 2. Types of Prompting

| Type | Meaning |
|---|---|
| Zero-shot | No examples provided |
| One-shot | One example provided |
| Few-shot | Multiple examples provided |

## 3. Practical DevOps Example

**Scenario:** Convert infrastructure details into Terraform resource names.

Prompt:

```text
Convert the following descriptions into Terraform resource names.

Example 1:
Input: Production Web Server
Output: production_web_server

Example 2:
Input: Development Database
Output: development_database

Now convert:
Input: Staging Application Server
Output:
```

Expected output:

```text
staging_application_server
```

Claude learns the expected pattern from the examples.

## 4. When to Use Few-Shot Prompting?

- When a specific output format is required.
- When following naming conventions.
- When classifying alerts or incidents.
- When generating consistent documentation.
- When converting data from one format to another.

## 5. Best Practices

- Provide clear and relevant examples.
- Use consistent input and output formats.
- Include different examples when handling multiple cases.
- Avoid contradictory examples.
- Keep examples relevant to the actual task.