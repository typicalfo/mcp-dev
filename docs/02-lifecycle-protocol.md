# MCP Server Lifecycle and Protocol

## Protocol Overview

MCP uses JSON-RPC 2.0 as its underlying RPC protocol. Clients and servers send requests to each other and respond accordingly. Notifications can be used when no response is required.

## Lifecycle Phases

### 1. Initialization

The initialization phase establishes the connection and negotiates capabilities between client and server.

#### Client → Server: Initialize Request

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2025-06-18",
    "capabilities": {
      "elicitation": {}
    },
    "clientInfo": {
      "name": "ExampleClient",
      "version": "1.0.0"
    }
  }
}
```

#### Server → Client: Initialize Response

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "protocolVersion": "2025-06-18",
    "capabilities": {
      "tools": {
        "listChanged": true
      },
      "resources": {}
    },
    "serverInfo": {
      "name": "ExampleServer",
      "version": "1.0.0"
    }
  }
}
```

#### Client → Server: Initialized Notification

```json
{
  "jsonrpc": "2.0",
  "method": "notifications/initialized"
}
```

### 2. Operation

During the operation phase, the client and server exchange messages according to the negotiated capabilities. Both parties must:

- Respect the negotiated protocol version
- Only use capabilities that were successfully negotiated

### 3. Shutdown

During the shutdown phase, one side (usually the client) cleanly terminates the protocol connection. The transport mechanism should be used to signal connection termination.

## Capability Negotiation

Capabilities establish which optional protocol features will be available during the session.

### Client Capabilities

| Capability     | Description                                       |
|----------------|---------------------------------------------------|
| `roots`        | Ability to provide filesystem roots               |
| `sampling`     | Support for LLM sampling requests                 |
| `elicitation`  | Support for server elicitation requests           |
| `experimental` | Support for non-standard experimental features    |

### Server Capabilities

| Capability     | Description                                       |
|----------------|---------------------------------------------------|
| `prompts`      | Offers prompt templates                           |
| `resources`    | Provides readable resources                       |
| `tools`        | Exposes callable tools                            |
| `logging`      | Emits structured log messages                     |
| `completions`  | Supports argument autocompletion                  |
| `experimental` | Support for non-standard experimental features    |

### Sub-capabilities

Capability objects can describe sub-capabilities like:

- `listChanged`: Support for list change notifications (for prompts, resources, and tools)
- `subscribe`: Support for subscribing to individual items' changes (resources only)

## Protocol Version

The current protocol version is `2025-06-18`. During initialization:

1. Client proposes a protocol version
2. Server responds with the version it will use (may differ)
3. If client doesn't support server's version, it should disconnect

For HTTP transport, the client must include the `MCP-Protocol-Version: <protocol-version>` header on all subsequent requests.

## Best Practices

1. **Always negotiate capabilities** before using optional features
2. **Handle version mismatches** gracefully
3. **Implement proper cleanup** during shutdown
4. **Validate all messages** according to the protocol specification
5. **Use appropriate transport** based on deployment needs (stdio for local, HTTP for remote)
