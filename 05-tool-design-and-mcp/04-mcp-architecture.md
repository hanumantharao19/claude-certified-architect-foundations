# MCP Architecture

## 1. MCP Architecture Overview

MCP follows a client-server architecture that connects AI applications with external tools and data sources.

Three main components:

1. MCP Host
2. MCP Client
3. MCP Server

## 2. MCP Components

| Component | Responsibility | Example |
|---|---|---|
| Host | Runs the AI application | Claude Desktop |
| Client | Manages connection to server | MCP Client |
| Server | Exposes capabilities | Kubernetes MCP Server |

## 3. MCP Server Capabilities

MCP servers expose three important capabilities:

| Capability | Purpose | DevOps Example |
|---|---|---|
| Tools | Perform actions | Restart a Kubernetes deployment |
| Resources | Provide data or context | Read Kubernetes configuration |
| Prompts | Provide reusable prompt templates | Kubernetes troubleshooting prompt |

**Remember:**
- Tools = Actions
- Resources = Data
- Prompts = Reusable instructions

## 4. MCP Communication Flow

1. Host creates an MCP Client.
2. Client connects to an MCP Server.
3. Client and server initialise communication.
4. Client discovers available capabilities.
5. Host can request a tool or resource through the client.
6. Server processes the request and returns a result.

MCP uses JSON-RPC messages for communication.

## 5. MCP Transport Options

Common transport options include:

- **STDIO:** Communication through standard input and output, commonly used for local servers.
- **Streamable HTTP:** HTTP-based communication, suitable for remote MCP servers.

## 6. Practical DevOps Example

**Scenario:** Claude needs to investigate a Kubernetes issue.

```text
Claude Host
    |
MCP Client
    |
Kubernetes MCP Server
    |
Kubernetes API
    |
Pod Status and Logs
```

Claude can use the returned information to explain the problem and suggest corrective actions.