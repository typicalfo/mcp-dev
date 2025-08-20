# MCP Transport Layer

## Overview

The transport layer manages communication channels and authentication between clients and servers. It handles connection establishment, message framing, and secure communication between MCP participants.

## Supported Transports

### 1. Stdio Transport

Uses standard input/output streams for direct process communication between local processes on the same machine.

**Characteristics:**
- Optimal performance with no network overhead
- Secure by default (no network exposure)
- Simple to implement
- Ideal for local integrations

**Message Flow:**
- Client spawns server process
- Messages exchanged via stdin/stdout
- Errors reported via stderr

### 2. Streamable HTTP Transport

Uses HTTP POST for client-to-server messages with optional Server-Sent Events (SSE) for streaming capabilities.

**Characteristics:**
- Enables remote server communication
- Supports standard HTTP authentication
- Can traverse firewalls and proxies
- Suitable for cloud deployments

**Authentication Methods:**
- Bearer tokens
- API keys
- Custom headers
- OAuth (recommended)

## Stdio Transport Implementation

### TypeScript Example

```typescript
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { Server } from "@modelcontextprotocol/sdk/server/index.js";

const server = new Server({
  name: "my-server",
  version: "1.0.0"
}, {
  capabilities: {
    tools: {},
    resources: {}
  }
});

// Create stdio transport
const transport = new StdioServerTransport();

// Start the server
await server.connect(transport);

// The server now listens on stdin and writes to stdout
```

### Python Example

```python
from mcp.server import Server
from mcp.server.stdio import stdio_server

server = Server("my-server")

# Define handlers...

# Run with stdio transport
async def main():
    async with stdio_server(server):
        await server.run()

if __name__ == "__main__":
    import asyncio
    asyncio.run(main())
```

## HTTP Transport Implementation

### Server Side (TypeScript)

```typescript
import express from 'express';
import { HttpServerTransport } from "@modelcontextprotocol/sdk/server/http.js";
import { Server } from "@modelcontextprotocol/sdk/server/index.js";

const app = express();
const server = new Server({
  name: "http-server",
  version: "1.0.0"
}, {
  capabilities: {
    tools: {},
    resources: {}
  }
});

// Create HTTP transport
const transport = new HttpServerTransport({
  endpoint: "/mcp",
  authenticateRequest: async (req) => {
    // Implement authentication logic
    const apiKey = req.headers['x-api-key'];
    if (!apiKey || !isValidApiKey(apiKey)) {
      throw new Error("Invalid API key");
    }
    return { authenticated: true };
  }
});

// Mount transport on Express app
transport.mount(app);

// Connect server to transport
await server.connect(transport);

// Start Express server
app.listen(3000, () => {
  console.log("MCP server listening on http://localhost:3000/mcp");
});
```

### Server Side (Python)

```python
from fastapi import FastAPI, HTTPException, Header
from mcp.server import Server
from mcp.server.http import http_server

app = FastAPI()
server = Server("http-server")

# Define handlers...

# Authentication middleware
async def authenticate(x_api_key: str = Header(...)):
    if not is_valid_api_key(x_api_key):
        raise HTTPException(status_code=401, detail="Invalid API key")
    return True

# Mount MCP endpoint
@app.post("/mcp")
async def mcp_endpoint(request: dict, authenticated: bool = Depends(authenticate)):
    return await http_server.handle_request(server, request)

# SSE endpoint for streaming
@app.get("/mcp/sse")
async def mcp_sse(authenticated: bool = Depends(authenticate)):
    return StreamingResponse(
        http_server.handle_sse(server),
        media_type="text/event-stream"
    )
```

## Transport Security

### Stdio Transport Security

- Process isolation provides natural security boundary
- No network exposure
- Access controlled by filesystem permissions
- Environment variables can pass sensitive configuration

### HTTP Transport Security

1. **Always use HTTPS in production**
2. **Implement proper authentication:**
   ```typescript
   authenticateRequest: async (req) => {
     // Check Authorization header
     const authHeader = req.headers.authorization;
     if (!authHeader?.startsWith('Bearer ')) {
       throw new Error("Missing bearer token");
     }
     
     const token = authHeader.slice(7);
     const valid = await validateToken(token);
     
     if (!valid) {
       throw new Error("Invalid token");
     }
     
     return { userId: getUserIdFromToken(token) };
   }
   ```

3. **Rate limiting:**
   ```typescript
   import rateLimit from 'express-rate-limit';
   
   const limiter = rateLimit({
     windowMs: 15 * 60 * 1000, // 15 minutes
     max: 100 // limit each IP to 100 requests per windowMs
   });
   
   app.use('/mcp', limiter);
   ```

4. **CORS configuration:**
   ```typescript
   import cors from 'cors';
   
   app.use(cors({
     origin: ['https://trusted-domain.com'],
     credentials: true
   }));
   ```

## Protocol Version Header

For HTTP transport, clients must include the protocol version header:

```
MCP-Protocol-Version: 2025-06-18
```

Example client request:

```typescript
const response = await fetch('https://server.com/mcp', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'MCP-Protocol-Version': '2025-06-18',
    'Authorization': 'Bearer token123'
  },
  body: JSON.stringify({
    jsonrpc: '2.0',
    id: 1,
    method: 'initialize',
    params: {
      protocolVersion: '2025-06-18',
      capabilities: {},
      clientInfo: {
        name: 'MyClient',
        version: '1.0.0'
      }
    }
  })
});
```

## Transport Selection Guidelines

### Use Stdio Transport When:

- Server runs on the same machine as client
- Maximum performance is required
- Simplicity is important
- Security through isolation is preferred

### Use HTTP Transport When:

- Server needs to be accessed remotely
- Multiple clients need to connect
- Cloud deployment is required
- Standard web infrastructure is preferred

## Connection Lifecycle

### Stdio Transport

1. Client spawns server process
2. Establishes pipe connections
3. Exchanges messages via JSON-RPC
4. Closes pipes to shutdown

### HTTP Transport

1. Client sends HTTP POST to initialize
2. Server validates authentication
3. Messages exchanged via HTTP POST
4. Optional SSE connection for server-initiated messages
5. Client closes connections to shutdown

## Error Handling

### Transport-Level Errors

```typescript
// Stdio transport
process.stderr.write(`Error: ${error.message}\n`);

// HTTP transport
res.status(500).json({
  jsonrpc: '2.0',
  error: {
    code: -32603,
    message: 'Internal error',
    data: { details: error.message }
  },
  id: req.body.id
});
```

### Connection Errors

Always implement reconnection logic for HTTP transport:

```typescript
class MCPClient {
  private async connectWithRetry(url: string, maxRetries = 3) {
    for (let i = 0; i < maxRetries; i++) {
      try {
        await this.connect(url);
        return;
      } catch (error) {
        if (i === maxRetries - 1) throw error;
        await this.delay(Math.pow(2, i) * 1000); // Exponential backoff
      }
    }
  }
}
```

## Best Practices

1. **Choose the right transport** based on deployment needs
2. **Implement proper authentication** for HTTP transport
3. **Use connection pooling** for HTTP clients
4. **Handle network failures** gracefully
5. **Monitor transport health** with heartbeats/ping
6. **Log transport events** for debugging
7. **Implement timeouts** for all operations
