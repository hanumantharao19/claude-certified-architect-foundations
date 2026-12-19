# What is Agentic AI?

## Introduction

Agentic AI is an approach where an AI system can understand a goal, decide the next steps, use tools and perform tasks with some level of autonomy.

Unlike a basic chatbot that mainly responds to questions, an AI agent can take actions through tools provided by its application.

## What can an AI Agent do?

- Understand user requirements.
- Break complex tasks into smaller steps.
- Decide which tool to use.
- Execute actions through tools.
- Observe tool results.
- Continue until the task is completed or stopped.

## Basic Agent Workflow

1. Receive user request.
2. Understand the objective.
3. Plan the next action.
4. Select and call a tool.
5. Observe the result.
6. Continue or return the final response.

## Real-Time DevOps Example

Suppose we build an AI DevOps assistant.

User request: "Check why my Kubernetes application is failing."

The agent can:

1. Read pod status using a Kubernetes tool.
2. Retrieve relevant pod logs.
3. Analyze the errors.
4. Suggest a possible fix.
5. Ask for approval before making changes.

## Important Exam Points

- Agents work towards a defined goal.
- Agents can use external tools.
- Agents can make decisions based on tool results.
- Agents can operate through multiple steps.
- Tool permissions and safety controls are important.
- More autonomy requires stronger monitoring and controls.

## Quick Revision

An AI agent uses an LLM, instructions, tools and an execution loop to work towards a goal.