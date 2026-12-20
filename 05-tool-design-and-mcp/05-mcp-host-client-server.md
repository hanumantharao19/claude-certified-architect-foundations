# MCP Host, Client, and Server

## 1. MCP Host

The Host is the AI application that interacts with users and manages MCP connections.

**Example:** Claude Desktop or another MCP-enabled AI application.

Responsibilities:
- Provides the AI interface.
- Manages MCP clients.
- Controls access to connected servers.
- Coordinates tool usage.

## 2. MCP Client

The Client is a component inside the Host that communicates with an MCP Server.

Responsibilities:
- Establishes server connections.
- Handles protocol communication.
- Discovers server capabilities.
- Sends requests and receives responses.

## 3. MCP Server

The Server exposes external capabilities to the AI application.

It can provide:
- Tools – perform actions.
- Resources – provide data.
- Prompts – provide reusable instructions.

**Example:** A Kubernetes MCP Server exposes tools to inspect pods and deployments.

## 4. How They Work Together

```text
User
  |
  v
MCP Host (Claude)
  |
  v
MCP Client
  |
  v
MCP Server
  |
  v
External System (Kubernetes)
```

Example workflow:

1. User asks Claude to check pod health.
2. Host uses its MCP Client.
3. Client sends a request to the Kubernetes MCP Server.
4. Server interacts with the Kubernetes API.
5. Server returns pod information.
6. Claude explains the results to the user.

## 5. Difference Between Host, Client, and Server

| Component | Main Responsibility |
|---|---|
| Host | Runs the AI application |
| Client | Communicates with MCP Server |
| Server | Exposes tools, resources, and prompts |