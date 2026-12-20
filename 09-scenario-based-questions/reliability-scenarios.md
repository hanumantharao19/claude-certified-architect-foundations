# Reliability Engineering – Architecture Scenarios

## 1. Introduction

Reliability is the ability of an AI application or system to operate consistently and recover from failures.

In agentic AI architectures, reliability is important because applications depend on multiple components:

- LLM providers
- MCP Servers
- External APIs
- Databases
- Agent workflows
- Vector databases
- Tool integrations

This document covers practical reliability scenarios and architecture decisions.

---

## 2. Scenario 1: LLM Provider Failure

### Business Requirement

An enterprise AI application uses Claude as its primary LLM provider.

Suddenly, the Claude API becomes unavailable.

The business wants the application to continue operating with minimal disruption.

### Questions

1. How would you design the architecture to handle LLM failures?
2. Should you implement a fallback LLM provider?
3. How would you handle API timeouts?
4. How would you prevent repeated failed requests?

### Solution

Implement:

- Retry mechanisms with exponential backoff.
- Request timeouts.
- Circuit breaker patterns.
- Fallback models where appropriate.
- Monitoring and alerting.
- Graceful degradation.

Example architecture:

User
  |
  v
AI Application
  |
  v
LLM Gateway
  |
  +---- Primary: Claude API
  |
  +---- Secondary: Approved fallback model

Important:

Fallback models must be evaluated for quality, security, and compatibility before production use.

---

## 3. Scenario 2: MCP Server Unavailability

### Business Requirement

An enterprise uses three MCP Servers:

- GitHub MCP Server
- Kubernetes MCP Server
- Jira MCP Server

The Kubernetes MCP Server becomes unavailable.

Other integrations must continue working.

### Questions

1. How would you isolate MCP Server failures?
2. Should one unavailable server stop the entire AI application?
3. How would you implement retries?
4. How would you monitor MCP Server health?

### Solution

- Isolate individual MCP connections.
- Apply connection timeouts.
- Use controlled retries.
- Implement exponential backoff.
- Monitor server health.
- Return meaningful errors.
- Allow unaffected integrations to continue operating.

Important:

Avoid cascading failures by isolating independent integrations.

---

## 4. Scenario 3: Rate Limiting and API Throttling

### Business Requirement

An AI application processes thousands of user requests.

The LLM provider starts returning HTTP 429 Too Many Requests errors.

### Questions

1. Why does rate limiting happen?
2. How would you handle HTTP 429 responses?
3. Should every request be retried immediately?
4. How would you control request volume?

### Solution

Implement:

- Exponential backoff with jitter.
- Respect Retry-After headers.
- Request queues.
- Concurrency limits.
- Token budgets.
- Per-user rate limits.
- Request prioritization.

Important:

Do not retry all requests immediately because this can increase provider overload.

---

## 5. Scenario 4: Agent Workflow Failure

### Business Requirement

An agent performs the following workflow:

1. Retrieve application logs.
2. Analyze errors.
3. Identify the root cause.
4. Create a Jira incident.
5. Notify the engineering team.

The workflow fails while creating the Jira incident.

### Questions

1. Should the entire workflow restart?
2. How would you handle partial failures?
3. How would you avoid duplicate Jira incidents?
4. How would you resume execution?

### Solution

Use:

- Workflow checkpoints.
- Step-level retries.
- Idempotency keys.
- Execution state tracking.
- Error handling.
- Dead-letter handling where appropriate.
- Human intervention for unresolved failures.

Important:

Resume from the failed step when safe rather than repeating every completed operation.

---

## 6. Scenario 5: Context Window Exhaustion

### Business Requirement

An AI assistant analyzes large application logs containing several hundred thousand lines.

The application exceeds the model's context window.

### Questions

1. Why does context window exhaustion occur?
2. How would you process large datasets?
3. Should all logs be sent to the LLM?
4. How would you preserve important information?

### Solution

Use:

- Log filtering.
- Chunking.
- Summarization.
- Retrieval-Augmented Generation (RAG).
- Relevant context selection.
- Token-budget management.
- Structured outputs.

Example:

Application Logs
      |
      v
Filtering
      |
      v
Chunking
      |
      v
Summarization
      |
      v
Relevant Context
      |
      v
Claude

Important:

Send relevant context rather than unnecessarily sending the entire dataset.

---

## 7. Scenario 6: Database Failure

### Business Requirement

An enterprise AI application uses PostgreSQL to store conversation history and workflow execution state.

The database becomes unavailable.

The application should recover without losing important workflow information.

### Questions

1. How would you handle database unavailability?
2. How would you protect conversation history?
3. What backup strategy would you implement?
4. How would you recover after a database failure?

### Solution

Implement:

- Database backups.
- Point-in-time recovery where supported.
- High availability.
- Connection pooling.
- Request timeouts.
- Retry mechanisms.
- Persistent workflow state.
- Recovery testing.

Important:

Do not assume that an LLM conversation or an agent execution is automatically persisted. Store critical state explicitly.

---

## 8. Scenario 7: External API Failure

### Business Requirement

An AI agent integrates with GitHub, Jira, and AWS APIs.

GitHub is temporarily unavailable, but Jira and AWS are operational.

### Questions

1. How would you isolate external API failures?
2. How would you handle API timeouts?
3. How would you implement retries?
4. How would you prevent cascading failures?

### Solution

- Use independent API clients.
- Configure timeouts.
- Implement circuit breakers.
- Retry transient failures.
- Apply exponential backoff.
- Monitor API latency and error rates.
- Provide graceful degradation.

Important:

A failure in one external dependency should not unnecessarily stop unrelated workflows.

---

## 9. Scenario 8: High Availability and Disaster Recovery

### Business Requirement

An enterprise runs an AI application in production.

The business requires:

- High availability.
- Minimal downtime.
- Recovery after infrastructure failure.
- Protection against data loss.

### Questions

1. What is High Availability?
2. What is Disaster Recovery?
3. What are RTO and RPO?
4. How would you design a resilient deployment?

### Solution

Consider:

- Multiple application instances.
- Load balancing.
- Health checks.
- Multi-zone deployment.
- Database replication.
- Automated backups.
- Disaster recovery procedures.
- Regular recovery testing.

Key concepts:

**RTO – Recovery Time Objective**

The maximum acceptable time to restore a service after a disruption.

**RPO – Recovery Point Objective**

The maximum acceptable amount of data loss measured in time.

Example:

RTO = 30 minutes  
RPO = 5 minutes

The service should recover within 30 minutes, with no more than five minutes of data loss.

---

## 10. Scenario 9: Circuit Breaker Pattern

### Business Requirement

An AI application repeatedly calls an external API that is experiencing failures.

Continuous requests increase latency and consume resources.

### Questions

1. What is the Circuit Breaker pattern?
2. Why is it useful?
3. What are its states?
4. How does it improve reliability?

### Solution

Three common states:

1. Closed – Requests are allowed.
2. Open – Requests are temporarily blocked.
3. Half-Open – A limited number of test requests are allowed.

Workflow:

Closed
  |
  | Failure threshold reached
  v
Open
  |
  | Recovery wait period
  v
Half-Open
  |
  +---- Successful test ----> Closed
  |
  +---- Failed test --------> Open

Important:

Circuit breakers prevent repeated calls to unhealthy dependencies.

---

## 11. Scenario 10: Observability and Reliability Monitoring

### Business Requirement

An enterprise AI application experiences slow responses and intermittent failures.

The operations team wants to identify the root cause.

### Questions

1. What metrics should be monitored?
2. How would you trace agent execution?
3. How would you identify slow MCP integrations?
4. How would you create meaningful alerts?

### Solution

Monitor:

- Request latency.
- Error rates.
- Token consumption.
- LLM API availability.
- MCP Server availability.
- Tool execution duration.
- Database latency.
- Queue depth.
- Retry counts.
- Workflow failure rates.

Use:

- Centralized logging.
- Distributed tracing.
- Metrics dashboards.
- Alerting.
- Correlation IDs.

Important:

AI observability should include both infrastructure metrics and application-level metrics.

---

## 12. Scenario 11: Idempotency and Duplicate Operations

### Business Requirement

An AI agent creates a cloud infrastructure resource.

The request times out, and the agent retries the operation.

A duplicate resource is created.

### Questions

1. What is idempotency?
2. Why is it important for agentic workflows?
3. How would you prevent duplicate operations?
4. Should every tool operation be retried?

### Solution

Implement:

- Idempotency keys.
- Resource existence checks.
- Request tracking.
- Operation state management.
- Safe retry policies.
- Reconciliation mechanisms.

Important:

A timeout does not necessarily mean that the original operation failed. Verify its outcome before retrying a non-idempotent operation.

---

## 13. Scenario 12: Graceful Degradation

### Business Requirement

An AI application depends on several services:

- Claude API
- Vector database
- MCP Servers
- Monitoring API
- Conversation database

The vector database becomes unavailable.

Users should still be able to perform basic tasks.

### Questions

1. What is graceful degradation?
2. Which application features can continue working?
3. How would you communicate reduced functionality?
4. How would you restore normal operation?

### Solution

- Identify critical and non-critical dependencies.
- Provide alternative functionality where safe.
- Disable affected capabilities temporarily.
- Display meaningful error messages.
- Monitor recovery.
- Restore normal functionality when dependencies become healthy.

Important:

Graceful degradation means maintaining useful functionality rather than allowing the entire application to fail.

---

## 14. Important Reliability Concepts

| Concept | Explanation |
|---|---|
| High Availability | Maintaining service availability |
| Disaster Recovery | Recovering after major disruptions |
| RTO | Maximum acceptable recovery time |
| RPO | Maximum acceptable data loss |
| Retry | Reattempting failed operations |
| Exponential Backoff | Increasing delay between retries |
| Circuit Breaker | Preventing repeated calls to failing dependencies |
| Timeout | Limiting how long an operation can wait |
| Idempotency | Repeating an operation without unintended duplicate effects |
| Graceful Degradation | Maintaining partial functionality during failures |
| Failover | Switching to an alternative component |
| Observability | Understanding system behavior through telemetry |
| Checkpointing | Persisting execution progress |
| Dead-Letter Queue | Holding messages that cannot be processed successfully |

---

## 15. Exam Preparation – Key Decision-Making Principles

When answering reliability architecture scenarios, consider:

1. Identify critical dependencies.
2. Understand failure modes.
3. Configure appropriate timeouts.
4. Use retries for transient failures.
5. Apply exponential backoff and jitter.
6. Use circuit breakers for unhealthy dependencies.
7. Design idempotent operations.
8. Persist important workflow state.
9. Implement high availability where required.
10. Define RTO and RPO based on business requirements.
11. Monitor latency, errors, and availability.
12. Prevent cascading failures.
13. Implement graceful degradation.
14. Test recovery procedures regularly.

---

## 16. Self-Assessment Questions

Try answering these without looking at the solutions.

1. Claude API returns HTTP 429. How should the application respond?
2. An MCP Server becomes unavailable. Should all other MCP integrations stop?
3. An agent creates a Jira incident but times out before receiving confirmation. How do you prevent duplicate incidents?
4. What is the difference between RTO and RPO?
5. How does a circuit breaker protect an application?
6. Why is exponential backoff better than immediate retries?
7. How would you process application logs exceeding the context window?
8. How would you recover an interrupted agent workflow?
9. What is the difference between High Availability and Disaster Recovery?
10. How would you design an AI application that continues providing basic functionality when a dependency fails?

---

## 17. Key Takeaways

Reliability in agentic AI is not only about keeping the LLM available.

It requires designing the complete application to handle failures across:

- LLM providers.
- MCP integrations.
- External APIs.
- Databases.
- Agent workflows.
- Infrastructure.
- Network connectivity.

A good AI architect designs systems that can detect failures, isolate problems, recover safely, and continue providing useful functionality.