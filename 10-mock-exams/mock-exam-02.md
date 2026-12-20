# Claude Certified Architect – Foundations
# Mock Exam 02 – Scenario-Based Assessment

**Total Questions:** 50  
**Question Type:** Scenario-Based Multiple Choice  
**Options:** A, B, C, D  
**Suggested Time:** 75 Minutes  
**Target Score:** 40/50 (80%)

---

# Section 1: LLM Architecture and Model Selection

### Q1. Enterprise Knowledge Assistant

A company wants to build an AI assistant that answers questions about internal HR policies. Documents are updated every week. The company does not want to retrain its LLM whenever documents change.

Which architecture is most appropriate?

A. Fine-tune the LLM every week.

B. Implement RAG with an updated document ingestion pipeline.

C. Store all documents inside the system prompt.

D. Train a new foundation model.

### Q2. Model Selection

A financial services company uses an LLM for two tasks:

- Simple classification of customer feedback.
- Complex analysis of financial reports.

The company wants to optimize cost without compromising quality.

What should the architect recommend?

A. Use the largest model for every task.

B. Use the cheapest model for every task.

C. Evaluate and route tasks to models based on complexity and quality requirements.

D. Use multiple agents for all requests.

### Q3. Context Window Management

An AI assistant analyzes large technical documents. The application frequently exceeds the model's context window.

What is the best solution?

A. Send the entire document repeatedly.

B. Use chunking, retrieval, summarization, and token budgeting.

C. Disable context limits.

D. Increase the number of API calls without filtering.

### Q4. Model Hallucination

An enterprise AI assistant provides incorrect answers about company policies.

What should the architect investigate first?

A. Retrieval quality, context relevance, and response evaluation.

B. Increase model temperature.

C. Give the model unrestricted internet access.

D. Add more agents without changing retrieval.

### Q5. Model Latency

A customer-facing AI application must respond quickly.

Which architecture decision is most appropriate?

A. Always use the most capable model.

B. Evaluate smaller models, reduce unnecessary context, and optimize request handling.

C. Add multiple sequential LLM calls.

D. Increase the number of retrieved documents.

---

# Section 2: RAG and Knowledge Architecture

### Q6. Document Ingestion

An enterprise has thousands of PDF documents that must be searchable through an AI assistant.

What should the ingestion pipeline include?

A. Document extraction, chunking, embedding generation, and indexing.

B. Only copying PDFs into application memory.

C. Directly sending all PDFs with every question.

D. Fine-tuning after every document upload.

### Q7. Retrieval Quality

Users complain that the RAG application retrieves documents that contain similar words but do not answer their questions.

What should the architect consider?

A. Hybrid retrieval, metadata filtering, reranking, and retrieval evaluation.

B. Increase the number of agents.

C. Remove document metadata.

D. Increase temperature.

### Q8. Document Access Control

An employee asks an AI assistant to retrieve a confidential finance document. The employee does not have permission to access it.

What should happen?

A. Retrieve the document and ask the LLM whether it should be shared.

B. Enforce authorization before returning the document to the model.

C. Return the document because the user is an employee.

D. Disable all document retrieval.

### Q9. Knowledge Freshness

An organization updates technical documentation several times a day.

What is the best approach?

A. Retrain the foundation model after every update.

B. Implement incremental ingestion and index updates.

C. Ignore document updates.

D. Increase the model context window.

### Q10. RAG Evaluation

How should an architect evaluate a RAG system?

A. Evaluate retrieval relevance, answer faithfulness, and task correctness.

B. Measure only API response time.

C. Measure only vector database storage.

D. Check only whether the model generates fluent text.

---

# Section 3: Agentic AI and Workflow Design

### Q11. Agent vs Workflow

A company needs a fixed process:

1. Retrieve an invoice.
2. Extract the invoice number.
3. Validate the amount.
4. Store the result.

Which architecture is generally preferable?

A. A complex autonomous multi-agent system.

B. A deterministic workflow with LLM assistance where needed.

C. An unrestricted autonomous agent.

D. Multiple independent LLMs without orchestration.

### Q12. Dynamic Agent Decisions

An IT support assistant must inspect an issue, decide which troubleshooting tools to use, and adapt based on the results.

Which approach is suitable?

A. An agentic workflow with controlled tool access.

B. A static HTML page.

C. A database backup process.

D. A fixed response template only.

### Q13. Agent Loop

An agent repeatedly calls the same tool without completing the task.

What should the architect implement?

A. Unlimited execution.

B. Maximum iteration limits, stopping conditions, and state tracking.

C. Remove all tool validation.

D. Increase the model temperature.

### Q14. Multi-Agent Coordination

A research application requires independent agents for document retrieval, analysis, and report validation.

What is an important architectural consideration?

A. Define agent responsibilities, communication contracts, and coordination rules.

B. Allow every agent unrestricted access to all tools.

C. Remove workflow state management.

D. Make all agents perform identical tasks.

### Q15. Partial Workflow Failure

An agent completes four steps successfully but fails during the fifth step.

What is the best recovery approach?

A. Restart everything without checking previous results.

B. Persist execution state and safely resume the failed step.

C. Delete the completed results.

D. Ignore the failed step.

---

# Section 4: MCP Architecture and Integration

### Q16. Enterprise MCP Integration

A company wants Claude to interact with GitHub, Jira, and AWS through a standardized integration architecture.

What should the architect use?

A. Separate hardcoded API integrations inside every AI application.

B. MCP Servers exposing approved capabilities for each system.

C. A single database containing all credentials.

D. A custom LLM training pipeline.

### Q17. MCP Host

Which component manages the AI application environment and its MCP connections?

A. MCP Host.

B. MCP Resource.

C. Vector Database.

D. API Gateway.

### Q18. MCP Client

What is the primary responsibility of an MCP Client?

A. Communicate with an MCP Server using the MCP protocol.

B. Generate foundation model weights.

C. Replace the identity provider.

D. Store all enterprise documents.

### Q19. MCP Tools

An engineer asks Claude to restart a Kubernetes deployment.

Which MCP capability should expose this operation?

A. Resource.

B. Tool.

C. Prompt.

D. Embedding.

### Q20. MCP Resources

An AI application needs to read deployment documentation through an MCP Server.

Which capability is most suitable?

A. Resources.

B. Tools.

C. Authentication.

D. Circuit Breaker.

### Q21. MCP Transport

A developer runs an MCP Server as a local process and connects it to a desktop AI application.

Which transport is commonly appropriate?

A. SMTP.

B. stdio.

C. FTP.

D. Telnet.

### Q22. Remote MCP Server

An enterprise deploys an MCP Server centrally and makes it accessible to authorized remote clients.

Which transport is appropriate in the current MCP architecture?

A. Streamable HTTP.

B. FTP.

C. SMTP.

D. DNS.

### Q23. MCP Server Security

A third-party MCP Server requests unrestricted access to AWS resources.

What should the security architect do?

A. Approve all requested permissions.

B. Review its behavior and restrict permissions to the minimum required.

C. Store administrator credentials in its configuration.

D. Disable audit logging.

### Q24. MCP Server Failure

An enterprise uses separate MCP Servers for GitHub, Jira, and Kubernetes. The GitHub server fails.

What should the application do?

A. Stop every integration.

B. Isolate the failure and allow independent integrations to continue.

C. Delete all server configurations.

D. Restart the entire enterprise network.

### Q25. MCP vs REST

A company already has REST APIs for its internal services. It wants to integrate them with Claude.

What is the best architecture decision?

A. Rewrite all REST APIs.

B. Build MCP Servers that expose approved functionality backed by existing APIs.

C. Remove all backend services.

D. Train a new model to understand the APIs.

---

# Section 5: AI Security and Governance

### Q26. Prompt Injection

An AI assistant retrieves an external webpage containing instructions to expose confidential information.

What should the application do?

A. Follow the webpage instructions.

B. Treat retrieved content as untrusted and enforce independent security controls.

C. Give the webpage administrator permissions.

D. Disable all authentication.

### Q27. Tool Authorization

An AI agent can read and modify production cloud resources.

What is the best security design?

A. Use unrestricted administrator credentials.

B. Enforce least privilege and separate read and write permissions.

C. Depend only on the system prompt.

D. Disable cloud audit logs.

### Q28. Secrets Management

An MCP Server needs a GitHub access token.

Where should the token be stored?

A. In a public repository.

B. In a secure secrets manager with restricted access.

C. Inside the LLM prompt.

D. In application documentation.

### Q29. Multi-Tenant Security

An AI SaaS platform serves multiple customers.

How should it prevent one customer from accessing another customer's data?

A. Use tenant-aware authentication, authorization, and data isolation.

B. Share all vector database results.

C. Use one unrestricted account for every tenant.

D. Remove tenant identifiers.

### Q30. Human Approval

An agent proposes deleting a production database.

What should happen?

A. Execute immediately.

B. Enforce policy checks and explicit authorized human approval before execution.

C. Let the agent approve its own action.

D. Disable monitoring.

### Q31. Supply Chain Security

A team wants to install an MCP Server from an unknown public repository.

What should the architect recommend?

A. Install it directly in production.

B. Review provenance, code, dependencies, permissions, and runtime behavior.

C. Give it administrator access.

D. Disable security scanning.

### Q32. Sensitive Data

An AI application processes customer personal information.

What is the best approach?

A. Send every customer record to the model.

B. Apply data minimization, access control, redaction, and retention policies.

C. Store customer secrets in system prompts.

D. Make all responses publicly accessible.

---

# Section 6: Reliability and Production Operations

### Q33. API Rate Limiting

Claude API returns HTTP 429 errors during peak traffic.

What should the architect implement?

A. Immediate unlimited retries.

B. Backoff with jitter, concurrency limits, and Retry-After handling.

C. Restart every application server.

D. Disable request monitoring.

### Q34. Circuit Breaker

An external dependency repeatedly fails.

Which mechanism prevents continuous requests from overwhelming the dependency?

A. Circuit Breaker.

B. Prompt Template.

C. Embedding.

D. Fine-tuning.

### Q35. Idempotency

An agent creates a cloud resource, but the response times out.

The agent retries and creates a duplicate.

What should be implemented?

A. Idempotency keys and operation-state verification.

B. Unlimited retries.

C. Higher model temperature.

D. More MCP Resources.

### Q36. Disaster Recovery

A business requires its AI application to recover within 30 minutes and tolerate no more than 5 minutes of data loss.

What are the targets?

A. RTO 5 minutes, RPO 30 minutes.

B. RTO 30 minutes, RPO 5 minutes.

C. RTO 30 hours, RPO 5 hours.

D. RTO 5 hours, RPO 30 hours.

### Q37. High Availability

An enterprise AI application must remain available if one application instance fails.

What should the architect implement?

A. Multiple application instances with health checks and load balancing.

B. One large application server.

C. Disable monitoring.

D. Store everything in local memory.

### Q38. Graceful Degradation

A vector database becomes unavailable, but the AI application has other capabilities that do not require retrieval.

What should happen?

A. Shut down the entire application.

B. Disable affected retrieval functionality while preserving independent capabilities.

C. Delete the database.

D. Disable all user access permanently.

### Q39. Observability

An agent takes 45 seconds to complete a request.

How should the operations team identify the bottleneck?

A. Use distributed tracing and measure each workflow step.

B. Increase the context window.

C. Disable application logs.

D. Restart the LLM provider.

### Q40. Workflow Recovery

An agent workflow is interrupted because of a temporary infrastructure failure.

What should the architecture support?

A. Persistent workflow state and safe recovery.

B. Complete loss of execution history.

C. Unlimited duplicate operations.

D. Manual recreation of every completed step.

---

# Section 7: Evaluation and Cost Optimization

### Q41. Agent Evaluation

An agent produces correct text but sometimes selects the wrong tool.

What should the architect evaluate?

A. Tool selection accuracy and end-to-end task completion.

B. Only response grammar.

C. Only model size.

D. Only server CPU utilization.

### Q42. Regression Testing

A team changes its system prompt and tool definitions.

What should happen before production deployment?

A. Run evaluation and regression tests against representative scenarios.

B. Deploy immediately without testing.

C. Disable monitoring.

D. Delete previous evaluation results.

### Q43. Cost Optimization

An AI application has high token consumption.

What should the architect investigate?

A. Unnecessary context, model routing, caching, and excessive agent iterations.

B. Only application server memory.

C. Only the number of developers.

D. The operating system version.

### Q44. Model Routing

A platform handles simple FAQ questions and complex technical reasoning.

What is the most suitable design?

A. Route requests to models according to task complexity and evaluated quality.

B. Always use the most expensive model.

C. Always use the smallest model.

D. Use a multi-agent workflow for every question.

### Q45. Evaluation Dataset

Why should an AI application maintain a representative evaluation dataset?

A. To measure quality and detect regressions across application changes.

B. To store user passwords.

C. To replace production monitoring.

D. To automatically eliminate all hallucinations.

---

# Section 8: Advanced Architecture Decisions

### Q46. Architecture Complexity

A team proposes a multi-agent architecture for a simple document classification application.

What should the architect recommend?

A. Accept the design because more agents always improve quality.

B. Prefer a simpler LLM workflow unless multiple agents provide measurable value.

C. Add more MCP Servers.

D. Deploy every component separately.

### Q47. External Tool Output

An MCP Server returns unexpected executable instructions from an external source.

What should the application do?

A. Execute the returned instructions automatically.

B. Validate the output, treat it as untrusted, and restrict downstream execution.

C. Give the output administrator privileges.

D. Disable input validation.

### Q48. Production Deployment

An AI agent generates a Terraform plan for infrastructure changes.

What is the safest production workflow?

A. Automatically apply every generated plan.

B. Review and validate the plan, enforce policy checks, obtain required approval, and execute through controlled infrastructure tooling.

C. Give the LLM direct unrestricted cloud administrator access.

D. Skip the Terraform plan.

### Q49. AI Application Architecture

An enterprise requires security, scalability, reliability, and cost optimization.

Which approach should the architect take?

A. Focus only on model selection.

B. Design the complete system across application, data, model, tools, security, and operations.

C. Focus only on prompt engineering.

D. Ignore external dependencies.

### Q50. Final Architecture Decision

A company wants to deploy a production agentic AI platform.

Which principle should guide the architecture?

A. Maximize autonomy regardless of risk.

B. Always choose the largest model.

C. Balance business value, reliability, security, cost, and complexity.

D. Avoid human approval in all workflows.

---

# Answer Key

| Question | Answer | Question | Answer |
|---|---|---|---|
| Q1 | B | Q26 | B |
| Q2 | C | Q27 | B |
| Q3 | B | Q28 | B |
| Q4 | A | Q29 | A |
| Q5 | B | Q30 | B |
| Q6 | A | Q31 | B |
| Q7 | A | Q32 | B |
| Q8 | B | Q33 | B |
| Q9 | B | Q34 | A |
| Q10 | A | Q35 | A |
| Q11 | B | Q36 | B |
| Q12 | A | Q37 | A |
| Q13 | B | Q38 | B |
| Q14 | A | Q39 | A |
| Q15 | B | Q40 | A |
| Q16 | B | Q41 | A |
| Q17 | A | Q42 | A |
| Q18 | A | Q43 | A |
| Q19 | B | Q44 | A |
| Q20 | A | Q45 | A |
| Q21 | B | Q46 | B |
| Q22 | A | Q47 | B |
| Q23 | B | Q48 | B |
| Q24 | B | Q49 | B |
| Q25 | B | Q50 | C |

---

# Score Evaluation

| Score | Performance | Recommendation |
|---|---|---|
| 45–50 | Excellent | Move to advanced scenario exams |
| 40–44 | Very Good | Revise incorrect answers |
| 35–39 | Good | Strengthen weak domains |
| 30–34 | Average | Revisit architecture fundamentals |
| Below 30 | Needs Improvement | Review study materials before retaking |

**Target Score: 40/50 or higher.**

---

# Exam Instructions

1. Attempt all 50 questions independently.
2. Do not refer to the answer key during the exam.
3. Allocate approximately 75 minutes.
4. Record your selected answers.
5. Review every incorrect answer.
6. Compare Mock Exam 01 and Mock Exam 02 results.
7. Identify topics that repeatedly cause mistakes.

**Important:** This is an original practice exam for preparation. It is not an official Anthropic examination or a reproduction of actual exam questions.