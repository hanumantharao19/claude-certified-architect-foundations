# Structured Outputs

## 1. What are Structured Outputs?

Structured outputs mean asking Claude to return information in a predefined format, such as JSON, XML, or a table.

They make AI responses easier for applications and automation scripts to process.

## 2. Common Output Formats

- JSON
- XML
- CSV
- Markdown tables

## 3. Practical DevOps Example

**Scenario:** Generate a JSON report for a Kubernetes pod issue.

Prompt:

```text
Analyse this Kubernetes issue.

Return the result in JSON with these fields:
- pod_name
- status
- root_cause
- recommended_action
```

Expected output:

```json
{
  "pod_name": "payment-api",
  "status": "CrashLoopBackOff",
  "root_cause": "Application startup failure",
  "recommended_action": "Check application logs"
}
```

## 4. Why Use Structured Outputs?

- Easy integration with Python scripts.
- Supports automated workflows.
- Makes responses predictable.
- Simplifies data extraction.
- Useful for APIs and downstream systems.

## 5. Important Concepts

**JSON Schema:** Defines the expected structure, properties, and data types of JSON data.

**Validation:** Checks whether the generated output follows the required structure.

**Schema enforcement:** Use supported structured-output features when strict format compliance is required. A prompt requesting JSON alone does not guarantee valid JSON.