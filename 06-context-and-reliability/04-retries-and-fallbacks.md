# Retries and Fallbacks

## 1. What are Retries?

Retries mean attempting an operation again when a temporary failure occurs.

Examples:
- Network timeout.
- Temporary API failure.
- Service unavailable.
- Rate-limit response.

## 2. What is Exponential Backoff?

Exponential backoff increases the waiting time between retry attempts.

Example:

```text
Attempt 1: Wait 1 second
Attempt 2: Wait 2 seconds
Attempt 3: Wait 4 seconds
Attempt 4: Wait 8 seconds
```

It prevents repeated requests from overwhelming a failing service.

## 3. What is a Fallback?

A fallback is an alternative approach used when the primary operation fails.

Example:

- Primary: Retrieve logs using a monitoring API.
- Fallback: Retrieve logs using the cloud CLI.

## 4. Retry vs Fallback

| Retry | Fallback |
|---|---|
| Attempts the same operation again | Uses an alternative approach |
| Useful for temporary failures | Useful when the primary method is unavailable |
| Example: Retry API request | Example: Use another data source |

## 5. Practical DevOps Example

**Scenario:** An AI agent checks application health through a monitoring API.

1. Monitoring API request fails due to timeout.
2. Agent retries using exponential backoff.
3. API continues to fail.
4. Agent uses an approved fallback health-check method.
5. Agent reports the result or failure.

## 6. Best Practices

- Set a maximum retry count.
- Use exponential backoff with jitter.
- Respect API rate limits and retry guidance.
- Retry only temporary failures.
- Use fallback methods carefully.
- Avoid duplicate operations for non-idempotent actions.