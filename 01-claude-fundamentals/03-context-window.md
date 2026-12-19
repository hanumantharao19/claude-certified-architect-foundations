# Context Window

## What is a Context Window?

A context window is the amount of information a model can consider during a single interaction.

It includes relevant conversation history, system instructions, user input and other content provided to the model.

## What does it contain?

- System instructions.
- User prompts.
- Previous conversation messages.
- Tool results.
- Other input provided to the model.

The generated response also uses the available context budget.

## Why is Context Management Important?

When an application sends too much unnecessary information:

- Token usage increases.
- API costs can increase.
- Important information becomes harder to manage.
- The available context limit may be reached.

## Context Management Techniques

**1. Summarization**

Summarize older conversation history to retain important information.

**2. Context filtering**

Send only relevant information to the model.

**3. Retrieval**

Retrieve relevant documents or data when required instead of sending everything.

**4. Compaction**

Compress or summarize conversation history to make room for future interactions.

**5. Prompt caching**

Reuse eligible repeated prompt content to improve efficiency and potentially reduce input costs.

## Real-Time DevOps Example

Suppose an AI assistant needs to troubleshoot a Kubernetes application.

Instead of sending all cluster logs, provide:
- Relevant pod logs.
- Deployment configuration.
- Recent error messages.
- Required environment details.

This keeps the context focused.

## Important Exam Points

- Context window defines the information available to the model.
- Conversation history consumes context.
- Tool results can also consume context.
- Context management improves efficiency.
- Summarization and retrieval help manage long conversations.
- Prompt caching is different from context compaction.

## Quick Revision

Context management means providing the right information to Claude at the right time without unnecessarily filling the context window.