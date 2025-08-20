# MCP Server Tools

## Overview

Tools are executable functions that AI applications can invoke to perform actions. They are model-controlled, meaning the LLM decides when and how to use them based on the conversation context.

## Tool Structure

Each tool consists of:

- **Name**: Unique identifier for the tool
- **Description**: Human-readable explanation of what the tool does
- **Input Schema**: JSON Schema defining the expected parameters

## Protocol Operations

### Tools List

Method: `tools/list`

Clients discover available tools by calling this method.

**Request:**
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/list"
}
```

**Response:**
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "tools": [
      {
        "name": "get_weather",
        "title": "Get Weather Information", 
        "description": "Retrieve current weather for a location",
        "inputSchema": {
          "type": "object",
          "properties": {
            "location": {
              "type": "string",
              "description": "City or location name"
            }
          },
          "required": ["location"]
        }
      }
    ]
  }
}
```

### Tool Execution

Method: `tools/call`

Execute a tool with the provided arguments.

**Request:**
```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/call",
  "params": {
    "name": "get_weather",
    "arguments": {
      "location": "San Francisco"
    }
  }
}
```

**Response:**
```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "content": {
      "type": "text",
      "text": "Current weather in San Francisco: 72°F, partly cloudy"
    }
  }
}
```

## Tool Implementation Examples

### TypeScript Example

```typescript
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";

const server = new Server({
  name: "weather-server",
  version: "1.0.0"
}, {
  capabilities: {
    tools: {}
  }
});

// Define available tools
server.setRequestHandler("tools/list", async () => {
  return {
    tools: [
      {
        name: "get_weather",
        title: "Get Weather",
        description: "Get current weather for a location",
        inputSchema: {
          type: "object",
          properties: {
            location: {
              type: "string",
              description: "City name"
            }
          },
          required: ["location"]
        }
      }
    ]
  };
});

// Handle tool execution
server.setRequestHandler("tools/call", async (request) => {
  if (request.params.name === "get_weather") {
    const location = request.params.arguments?.location;
    // Implement weather fetching logic here
    const weather = await fetchWeather(location);
    
    return {
      content: {
        type: "text",
        text: `Weather in ${location}: ${weather}`
      }
    };
  }
  
  throw new Error(`Unknown tool: ${request.params.name}`);
});
```

### Python Example

```python
from mcp.server import Server, NotificationOptions
from mcp.server.stdio import stdio_server

server = Server("weather-server")

@server.list_tools()
async def list_tools():
    """List available tools."""
    return [
        {
            "name": "get_weather",
            "title": "Get Weather",
            "description": "Get current weather for a location",
            "inputSchema": {
                "type": "object",
                "properties": {
                    "location": {
                        "type": "string",
                        "description": "City name"
                    }
                },
                "required": ["location"]
            }
        }
    ]

@server.call_tool()
async def call_tool(name: str, arguments: dict):
    """Execute a tool."""
    if name == "get_weather":
        location = arguments.get("location")
        # Implement weather fetching logic
        weather = await fetch_weather(location)
        
        return {
            "content": {
                "type": "text",
                "text": f"Weather in {location}: {weather}"
            }
        }
    
    raise ValueError(f"Unknown tool: {name}")
```

## Best Practices

1. **Clear Naming**: Use descriptive, action-oriented names (e.g., `create_file`, `send_email`)

2. **Comprehensive Descriptions**: Provide detailed descriptions that help the LLM understand when to use the tool

3. **Input Validation**: Always validate input parameters against the schema

4. **Error Handling**: Return clear error messages for invalid inputs or failed operations

5. **Idempotency**: Design tools to be safe to retry when possible

6. **Security**: Never expose sensitive operations without proper authorization

7. **Rate Limiting**: Implement appropriate rate limits for resource-intensive operations

## Tool Response Format

Tools can return various content types:

- **Text**: Plain text responses
- **Image**: Base64-encoded images
- **Resource**: References to MCP resources

Example multi-content response:

```json
{
  "content": [
    {
      "type": "text",
      "text": "Analysis complete"
    },
    {
      "type": "image",
      "data": "base64-encoded-image-data",
      "mimeType": "image/png"
    }
  ]
}
```

## Dynamic Tool Updates

If server capabilities include `listChanged: true`, servers can notify clients when tools change:

```json
{
  "jsonrpc": "2.0",
  "method": "tools/list_changed"
}
```

Clients should then re-fetch the tool list to get updated information.
