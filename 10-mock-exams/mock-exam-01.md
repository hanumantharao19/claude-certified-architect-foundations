# Claude Certified Architect – Foundations
# Mock Exam 01

**Total Questions:** 50  
**Question Type:** Multiple Choice  
**Options:** A, B, C, D  
**Suggested Time:** 75 Minutes  
**Passing Target:** 80%

---

## Section 1: LLM Fundamentals

### Q1. An enterprise wants to build an AI application that answers questions using internal company documents. Which approach is most suitable?

A. Train a new LLM from scratch.

B. Use RAG to retrieve relevant internal documents and provide them as context.

C. Increase the system prompt length.

D. Store all documents directly in the application source code.

### Q2. What is a token in an LLM?

A. A complete paragraph.

B. A unit of text processed by the model.

C. An API authentication key.

D. A database record.

### Q3. An application requires complex reasoning and multiple tool interactions. What should an architect evaluate when selecting a model?

A. Only the model's response speed.

B. Only the API price.

C. Reasoning capability, tool-use performance, latency, and cost.

D. Only the model's context window.

### Q4. What happens when an LLM request exceeds the model's context window?

A. The model automatically increases its context window.

B. The request may be rejected or require context reduction.

C. The model automatically creates a vector database.

D. The API converts the request into a training dataset.

### Q5. An AI application generates inconsistent responses. What is the best first step?

A. Increase the number of agents.

B. Provide clearer instructions, relevant context, and evaluation tests.

C. Always select the largest model.

D. Remove all system instructions.

---

## Section 2: Prompt Engineering and Context Management

### Q6. What is the primary purpose of a system prompt?

A. To store application logs.

B. To define high-level behavior and instructions for the model.

C. To authenticate users.

D. To create vector embeddings.

### Q7. An application requires Claude to return valid JSON. What should the architect implement?

A. Ask for JSON without validation.

B. Define the expected schema and validate the response.

C. Increase temperature to maximum.

D. Remove output instructions.

### Q8. What is the main benefit of few-shot prompting?

A. It provides examples that demonstrate the expected behavior.

B. It increases database storage.

C. It automatically fine-tunes the model.

D. It eliminates the need for evaluation.

### Q9. An application sends thousands of lines of logs to an LLM. The request exceeds the context window. What should the architect do?

A. Send the same request repeatedly.

B. Filter, chunk, summarize, and retrieve relevant information.

C. Disable token limits.

D. Increase the number of MCP Servers.

### Q10. What is prompt injection?

A. A method for increasing model context.

B. An attack that attempts to manipulate model behavior through malicious instructions.

C. A database indexing technique.

D. A model training algorithm.

---

## Section 3: RAG Architecture

### Q11. What is the primary purpose of Retrieval-Augmented Generation?

A. To replace the LLM.

B. To provide relevant external knowledge to the LLM at query time.

C. To increase GPU memory.

D. To eliminate the need for databases.

### Q12. What is an embedding?

A. A numerical representation of data in a vector space.

B. A user authentication token.

C. An application log.

D. A database password.

### Q13. In a RAG architecture, what is the responsibility of a vector database?

A. Execute operating system commands.

B. Store and retrieve vector representations based on similarity.

C. Authenticate the LLM.

D. Generate system prompts.

### Q14. An enterprise RAG application retrieves irrelevant documents. What should the architect investigate?

A. Chunking strategy, embeddings, metadata filters, and retrieval quality.

B. Only the application server CPU.

C. The number of frontend developers.

D. The operating system theme.

### Q15. Company documents change frequently. Which approach is generally more appropriate for keeping answers current?

A. Retrain the entire LLM after every document change.

B. Update the RAG knowledge base and retrieval index.

C. Increase the temperature.

D. Remove the vector database.

---

## Section 4: Agentic AI Architecture

### Q16. What distinguishes an AI agent from a basic LLM application?

A. An agent can use tools and coordinate multi-step actions toward a goal.

B. An agent never uses an LLM.

C. An agent only generates static text.

D. An agent does not need instructions.

### Q17. An application only needs to classify customer feedback into positive, negative, and neutral categories. What is the best architecture?

A. A multi-agent architecture.

B. A simple LLM-based classification workflow.

C. A distributed Kubernetes cluster of agents.

D. A complex autonomous workflow.

### Q18. What is the purpose of tool calling?

A. Allowing an LLM application to invoke external functionality.

B. Increasing the model's training dataset.

C. Replacing authentication.

D. Automatically creating databases.

### Q19. An agent repeatedly calls tools without completing its task. What should the architect introduce?

A. Unlimited tool execution.

B. Explicit stopping conditions, iteration limits, and workflow state management.

C. More system prompts without evaluation.

D. Unrestricted permissions.

### Q20. When is a multi-agent architecture justified?

A. Every time an LLM is used.

B. When independent responsibilities or specialized workflows justify coordination overhead.

C. For every simple question-answering application.

D. Only when using Kubernetes.

---

## Section 5: MCP Architecture

### Q21. What is the primary purpose of Model Context Protocol (MCP)?

A. To replace all REST APIs.

B. To standardize how AI applications connect to external tools and data sources.

C. To train foundation models.

D. To replace cloud infrastructure.

### Q22. What is the responsibility of an MCP Host?

A. Provide the AI application environment and manage MCP connections.

B. Store all LLM training data.

C. Replace the external database.

D. Generate embeddings automatically.

### Q23. What is the responsibility of an MCP Client?

A. Communicate with an MCP Server using the MCP protocol.

B. Train an LLM.

C. Manage cloud billing.

D. Replace the identity provider.

### Q24. Which MCP capability is designed for executable operations?

A. Resources.

B. Tools.

C. Prompts.

D. Embeddings.

### Q25. Which MCP capability exposes contextual data?

A. Resources.

B. Tools.

C. Authentication.

D. Load balancing.

### Q26. What is the purpose of MCP Prompts?

A. Store application passwords.

B. Provide reusable prompt templates.

C. Execute Kubernetes deployments directly.

D. Replace MCP Clients.

### Q27. Which transport is commonly used for local MCP Server communication?

A. SMTP.

B. stdio.

C. FTP.

D. DNS.

### Q28. Which transport is used for remote MCP communication in the current MCP architecture?

A. Streamable HTTP.

B. FTP.

C. Telnet.

D. SMTP.

### Q29. Does MCP replace REST APIs?

A. Yes, all REST APIs must be migrated to MCP.

B. No, MCP Servers can expose functionality backed by existing REST APIs.

C. Yes, MCP eliminates all backend services.

D. No, because MCP cannot connect to external systems.

### Q30. An enterprise uses GitHub, Jira, and Kubernetes integrations. One MCP Server becomes unavailable. What is the best architecture approach?

A. Stop the entire AI application.

B. Isolate failures and allow independent integrations to continue.

C. Delete all MCP configurations.

D. Restart every external system.

---

## Section 6: Security

### Q31. What is the principle of least privilege?

A. Give every user administrator permissions.

B. Provide only the permissions necessary to perform a task.

C. Disable authentication.

D. Allow unrestricted tool access.

### Q32. What is the difference between authentication and authorization?

A. Both have exactly the same purpose.

B. Authentication verifies identity; authorization determines permitted access.

C. Authentication stores logs; authorization generates tokens.

D. Authentication encrypts data; authorization decrypts data.

### Q33. An MCP Server needs AWS credentials. Where should credentials be stored?

A. Directly in source code.

B. In a secrets manager with controlled access.

C. In a public Git repository.

D. Inside the system prompt.

### Q34. An AI agent retrieves a document containing malicious instructions. What should the application do?

A. Follow all retrieved instructions.

B. Treat retrieved content as untrusted data and enforce independent security controls.

C. Give the document administrator permissions.

D. Disable authorization.

### Q35. How should an enterprise protect production infrastructure from unauthorized AI operations?

A. Give the AI unrestricted administrator access.

B. Enforce IAM/RBAC policies, least privilege, and approval for sensitive operations.

C. Depend only on prompt instructions.

D. Disable audit logs.

### Q36. What is indirect prompt injection?

A. An attack embedded in external content that may influence the model.

B. A method for increasing context windows.

C. A model deployment strategy.

D. A database replication mechanism.

### Q37. How should a multi-tenant AI application protect customer information?

A. Store all customer data in a shared unrestricted namespace.

B. Enforce tenant-scoped authentication, authorization, and data isolation.

C. Allow every customer to access all documents.

D. Disable retrieval filtering.

---

## Section 7: Reliability and Observability

### Q38. An external API returns HTTP 429. What should the application generally do?

A. Retry continuously without waiting.

B. Respect rate limits and Retry-After guidance, using controlled backoff.

C. Restart the entire infrastructure.

D. Disable authentication.

### Q39. What is the purpose of a circuit breaker?

A. Prevent repeated calls to an unhealthy dependency.

B. Increase model temperature.

C. Generate embeddings.

D. Store conversation history.

### Q40. What is idempotency?

A. Repeating an operation without unintended duplicate effects.

B. Executing an operation multiple times to create duplicates.

C. Disabling API retries.

D. Increasing request latency.

### Q41. What does RTO represent?

A. Maximum acceptable recovery time after a disruption.

B. Maximum acceptable data loss measured in time.

C. Total request output.

D. Average model response length.

### Q42. What does RPO represent?

A. Recovery processing overhead.

B. Maximum acceptable data loss measured in time.

C. Maximum CPU utilization.

D. API request timeout.

### Q43. An AI workflow has five steps. The fifth step fails after the first four succeed. What is the best recovery strategy?

A. Always restart all five steps.

B. Persist workflow state and safely resume from the failed step.

C. Delete all completed results.

D. Ignore the failure.

### Q44. Which approach helps identify latency across an agent workflow?

A. Distributed tracing.

B. Increasing prompt temperature.

C. Disabling logs.

D. Increasing the context window.

---

## Section 8: Evaluation and Production Architecture

### Q45. Why is evaluation important for an AI application?

A. It measures application quality, reliability, and behavior against defined criteria.

B. It replaces security controls.

C. It automatically eliminates hallucinations.

D. It removes the need for monitoring.

### Q46. How should an architect evaluate an agentic AI application?

A. Test only whether the final text looks good.

B. Evaluate tool selection, execution, task completion, security, and reliability.

C. Test only frontend performance.

D. Ignore failed executions.

### Q47. An enterprise AI application has high token consumption. What should the architect investigate?

A. Context relevance, model selection, prompt caching, and unnecessary agent iterations.

B. Only server disk capacity.

C. Only the number of developers.

D. The operating system version.

### Q48. What is graceful degradation?

A. Completely shutting down the application whenever one dependency fails.

B. Maintaining useful partial functionality when a dependency becomes unavailable.

C. Disabling monitoring.

D. Removing all fallback mechanisms.

### Q49. An AI agent can modify production infrastructure. What is the safest approach for sensitive changes?

A. Allow unrestricted autonomous execution.

B. Separate planning, policy validation, human approval, execution, and verification.

C. Disable audit logging.

D. Store approval instructions only in the prompt.

### Q50. What is the most important principle when designing a production agentic AI system?

A. Always use the largest model.

B. Always use multiple agents.

C. Balance business requirements, security, reliability, cost, and operational complexity.

D. Avoid monitoring to reduce infrastructure costs.

---

# Answer Key

| Question | Answer | Question | Answer |
|---|---|---|---|
| Q1 | B | Q26 | B |
| Q2 | B | Q27 | B |
| Q3 | C | Q28 | A |
| Q4 | B | Q29 | B |
| Q5 | B | Q30 | B |
| Q6 | B | Q31 | B |
| Q7 | B | Q32 | B |
| Q8 | A | Q33 | B |
| Q9 | B | Q34 | B |
| Q10 | B | Q35 | B |
| Q11 | B | Q36 | A |
| Q12 | A | Q37 | B |
| Q13 | B | Q38 | B |
| Q14 | A | Q39 | A |
| Q15 | B | Q40 | A |
| Q16 | A | Q41 | A |
| Q17 | B | Q42 | B |
| Q18 | A | Q43 | B |
| Q19 | B | Q44 | A |
| Q20 | B | Q45 | A |
| Q21 | B | Q46 | B |
| Q22 | A | Q47 | A |
| Q23 | A | Q48 | B |
| Q24 | B | Q49 | B |
| Q25 | A | Q50 | C |

---

# Score Evaluation

| Score | Performance | Recommendation |
|---|---|---|
| 45–50 | Excellent | Revise advanced architecture scenarios |
| 40–44 | Very Good | Review incorrect answers |
| 35–39 | Good | Strengthen weak topics |
| 30–34 | Average | Revisit fundamentals |
| Below 30 | Needs Improvement | Review the study materials before retaking |

**Target score: 40/50 or higher.**

---

# Exam Instructions

1. Attempt all 50 questions without referring to study notes.
2. Select only one answer per question.
3. Spend approximately 75 minutes.
4. Record incorrect answers.
5. Review the relevant topic in `answer-explanations.md`.
6. Retake the exam after revision.

**Important:** This is an original practice exam, not an official Anthropic exam or a reproduction of actual exam questions.