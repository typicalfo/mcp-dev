# MCP Server SDKs and Implementation

## Available SDKs

MCP provides official SDKs in multiple languages:

- **TypeScript/JavaScript** - Full-featured, most examples available
- **Python** - Full-featured with async support
- **Go** - Performance-focused implementation
- **Kotlin/Java** - JVM-based implementation
- **Swift** - Native iOS/macOS support
- **C#/.NET** - Windows and cross-platform support
- **Ruby** - Dynamic language support
- **Rust** - Systems programming support

## TypeScript SDK

### Installation

```bash
npm install @modelcontextprotocol/sdk
```

### Basic Server Setup

```typescript
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";

// Create server instance
const server = new Server(
  {
    name: "my-mcp-server",
    version: "1.0.0"
  },
  {
    capabilities: {
      tools: {},
      resources: {},
      prompts: {}
    }
  }
);

// Set up handlers
server.setRequestHandler("tools/list", async () => {
  return { tools: [] };
});

server.setRequestHandler("resources/list", async () => {
  return { resources: [] };
});

// Start server
const transport = new StdioServerTransport();
await server.connect(transport);
```

### Package.json Configuration

```json
{
  "name": "my-mcp-server",
  "version": "1.0.0",
  "type": "module",
  "main": "dist/index.js",
  "scripts": {
    "build": "tsc",
    "start": "node dist/index.js"
  },
  "dependencies": {
    "@modelcontextprotocol/sdk": "^0.5.0"
  },
  "devDependencies": {
    "@types/node": "^20.0.0",
    "typescript": "^5.0.0"
  }
}
```

### TypeScript Configuration

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "Node16",
    "moduleResolution": "Node16",
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

## Python SDK

### Installation

```bash
pip install mcp
```

### Basic Server Setup

```python
import asyncio
from mcp.server import Server, NotificationOptions
from mcp.server.stdio import stdio_server

# Create server instance
server = Server("my-mcp-server")

# Set up tool handler
@server.list_tools()
async def handle_list_tools():
    return [
        {
            "name": "example_tool",
            "title": "Example Tool",
            "description": "An example tool",
            "inputSchema": {
                "type": "object",
                "properties": {
                    "message": {
                        "type": "string",
                        "description": "A message"
                    }
                },
                "required": ["message"]
            }
        }
    ]

@server.call_tool()
async def handle_call_tool(name: str, arguments: dict):
    if name == "example_tool":
        return {
            "content": [{
                "type": "text",
                "text": f"You said: {arguments['message']}"
            }]
        }
    raise ValueError(f"Unknown tool: {name}")

# Set up resource handler
@server.list_resources()
async def handle_list_resources():
    return [
        {
            "uri": "example://resource",
            "name": "Example Resource",
            "mimeType": "text/plain"
        }
    ]

@server.read_resource()
async def handle_read_resource(uri: str):
    if uri == "example://resource":
        return {
            "contents": [{
                "uri": uri,
                "mimeType": "text/plain",
                "text": "This is example content"
            }]
        }
    raise ValueError(f"Unknown resource: {uri}")

# Run server
async def main():
    async with stdio_server(server):
        await server.run()

if __name__ == "__main__":
    asyncio.run(main())
```

### Requirements File

```txt
mcp>=0.5.0
```

## Go SDK

### Installation

```bash
go get github.com/modelcontextprotocol/go-sdk
```

### Basic Server Setup

```go
package main

import (
    "context"
    "log"
    
    "github.com/modelcontextprotocol/go-sdk/pkg/server"
    "github.com/modelcontextprotocol/go-sdk/pkg/stdio"
)

func main() {
    // Create server
    s := server.NewServer(
        "my-mcp-server",
        "1.0.0",
        server.WithTools(),
        server.WithResources(),
    )
    
    // Register tool handler
    s.HandleToolList(func(ctx context.Context) ([]server.Tool, error) {
        return []server.Tool{
            {
                Name:        "example_tool",
                Title:       "Example Tool",
                Description: "An example tool",
                InputSchema: map[string]interface{}{
                    "type": "object",
                    "properties": map[string]interface{}{
                        "message": map[string]interface{}{
                            "type":        "string",
                            "description": "A message",
                        },
                    },
                    "required": []string{"message"},
                },
            },
        }, nil
    })
    
    s.HandleToolCall(func(ctx context.Context, name string, args map[string]interface{}) (*server.CallToolResult, error) {
        if name == "example_tool" {
            message := args["message"].(string)
            return &server.CallToolResult{
                Content: []server.Content{
                    {
                        Type: "text",
                        Text: "You said: " + message,
                    },
                },
            }, nil
        }
        return nil, fmt.Errorf("unknown tool: %s", name)
    })
    
    // Start server with stdio transport
    transport := stdio.NewTransport()
    if err := s.Serve(transport); err != nil {
        log.Fatal(err)
    }
}
```

## Common Implementation Patterns

### Error Handling

Always implement proper error handling:

```typescript
server.setRequestHandler("tools/call", async (request) => {
  try {
    const { name, arguments: args } = request.params;
    
    // Validate inputs
    if (!name) {
      throw new Error("Tool name is required");
    }
    
    // Execute tool
    const result = await executeTool(name, args);
    return result;
    
  } catch (error) {
    // Log error for debugging
    console.error(`Tool execution failed: ${error.message}`);
    
    // Return error response
    throw {
      code: -32000,
      message: `Tool execution failed: ${error.message}`,
      data: { tool: request.params.name }
    };
  }
});
```

### Async Operations

All SDK operations support async/await:

```python
@server.call_tool()
async def handle_call_tool(name: str, arguments: dict):
    # Async database query
    async with aiohttp.ClientSession() as session:
        async with session.get(f"https://api.example.com/{name}") as response:
            data = await response.json()
    
    return {
        "content": [{
            "type": "text",
            "text": json.dumps(data)
        }]
    }
```

### Logging

Implement structured logging:

```typescript
server.setRequestHandler("tools/call", async (request) => {
  const startTime = Date.now();
  const { name, arguments: args } = request.params;
  
  console.log({
    event: "tool_call_start",
    tool: name,
    timestamp: new Date().toISOString()
  });
  
  try {
    const result = await executeTool(name, args);
    
    console.log({
      event: "tool_call_success",
      tool: name,
      duration: Date.now() - startTime,
      timestamp: new Date().toISOString()
    });
    
    return result;
  } catch (error) {
    console.error({
      event: "tool_call_error",
      tool: name,
      error: error.message,
      duration: Date.now() - startTime,
      timestamp: new Date().toISOString()
    });
    throw error;
  }
});
```

## Testing Your Server

### Using MCP Inspector

The MCP Inspector is the primary tool for testing:

```bash
# Install globally
npm install -g @modelcontextprotocol/inspector

# Run inspector with your server
mcp-inspector node path/to/your/server.js
```

### Unit Testing

Example test structure:

```typescript
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { describe, it, expect } from "vitest";

describe("MCP Server", () => {
  let server: Server;
  
  beforeEach(() => {
    server = new Server({
      name: "test-server",
      version: "1.0.0"
    }, {
      capabilities: { tools: {} }
    });
  });
  
  it("should list tools", async () => {
    server.setRequestHandler("tools/list", async () => ({
      tools: [{
        name: "test_tool",
        title: "Test Tool",
        description: "A test tool"
      }]
    }));
    
    const result = await server.handleRequest({
      jsonrpc: "2.0",
      id: 1,
      method: "tools/list",
      params: {}
    });
    
    expect(result.result.tools).toHaveLength(1);
    expect(result.result.tools[0].name).toBe("test_tool");
  });
});
```

## Deployment Considerations

### Environment Variables

```typescript
const config = {
  apiKey: process.env.API_KEY || "",
  baseUrl: process.env.BASE_URL || "https://api.example.com",
  logLevel: process.env.LOG_LEVEL || "info"
};

if (!config.apiKey) {
  throw new Error("API_KEY environment variable is required");
}
```

### Health Checks

For HTTP transport:

```typescript
app.get("/health", (req, res) => {
  res.json({
    status: "healthy",
    version: server.serverInfo.version,
    uptime: process.uptime()
  });
});
```

### Graceful Shutdown

```typescript
process.on("SIGTERM", async () => {
  console.log("SIGTERM received, shutting down gracefully");
  
  // Close server connections
  await server.close();
  
  // Clean up resources
  await cleanup();
  
  process.exit(0);
});
```
