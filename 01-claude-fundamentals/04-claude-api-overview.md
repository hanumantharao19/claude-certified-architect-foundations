# Claude API Overview

## What is Claude API?

Claude API allows developers to integrate Claude models into their own applications.

Instead of using Claude only through the web interface, developers can send requests from Python, JavaScript or other applications.

## How does Claude API work?

1. Application sends a request.
2. API authenticates the request.
3. Claude processes the input.
4. Claude generates a response.
5. API returns the response to the application.

## Important API Concepts

**API Key:** Used to authenticate API requests.

**Messages API:** Main API used to send messages and receive responses from Claude.

**System Prompt:** Provides instructions that guide Claude's behaviour.

**Model Selection:** Specifies which Claude model should process the request.

**Max Tokens:** Controls the maximum output tokens allowed for a response.

**Temperature:** Controls response randomness where supported.

## Example: DevOps Application

Suppose we want to build an AI assistant that explains Terraform errors.

1. User provides a Terraform error.
2. Python application sends the error to Claude API.
3. Claude analyzes the error.
4. Claude returns an explanation and possible solution.
5. Python application displays the response.

## API Authentication

Claude API uses an API key for authentication.

Never hardcode API keys in source code or commit them to GitHub.

Use environment variables or a secure secrets manager.

## Important Exam Points

- Claude API enables application integration.
- Messages API handles conversational requests.
- API authentication protects access.
- System prompts provide instructions.
- Model selection affects cost, speed and capabilities.
- API errors and rate limits should be handled properly.
- API keys must be stored securely.

## Quick Revision

Claude API allows developers to integrate Claude models into applications and build AI-powered workflows using programming languages such as Python and JavaScript.

Official documentation: https://platform.claude.com/docs/en/api/overview