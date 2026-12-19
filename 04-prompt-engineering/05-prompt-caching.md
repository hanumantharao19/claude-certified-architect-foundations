# Prompt Caching

## 1. What is Prompt Caching?

Prompt caching is a technique that allows Claude to reuse previously processed prompt content instead of processing the same content repeatedly.

It helps reduce:
- API costs.
- Response latency.
- Repeated processing of large prompts.

## 2. How Does It Work?

1. Send a prompt containing reusable content.
2. Claude processes and caches eligible content.
3. Send another request with the same reusable content.
4. Claude can read the cached content instead of processing it again.

**Important:** Cache reuse depends on matching content, cache configuration, and cache lifetime.

## 3. Practical DevOps Example

**Scenario:** A DevOps assistant repeatedly analyses a large Terraform repository.

Reusable context:
- Infrastructure architecture.
- Coding standards.
- Security policies.
- Terraform module documentation.

Instead of repeatedly processing this large context, prompt caching can reduce repeated processing costs and latency.

## 4. Important Concepts

| Concept | Meaning |
|---|---|
| Cache write | Store eligible prompt content in cache |
| Cache read | Reuse previously cached content |
| Cache lifetime (TTL) | How long cached content remains available |
| Cache hit | A request successfully reuses cached content |

## 5. Best Practices

- Cache large, reusable prompt sections.
- Keep frequently changing content separate.
- Place reusable instructions before dynamic user input.
- Consider cache lifetime and cost.
- Monitor cache reads and writes.

