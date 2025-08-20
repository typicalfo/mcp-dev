# MCP Server Prompts

## Overview

Prompts are reusable templates that help structure interactions with language models. They are user-controlled, meaning they are exposed from servers to clients with the intention of the user being able to explicitly select them for use.

## Prompt Structure

Each prompt consists of:

- **Name**: Unique identifier for the prompt
- **Title**: Human-readable title
- **Description**: Explanation of what the prompt does
- **Arguments**: Parameters that customize the prompt
- **Content**: The actual prompt template

## Protocol Operations

### Prompts List

Method: `prompts/list`

Discover available prompts from the server.

**Request:**
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "prompts/list"
}
```

**Response:**
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "prompts": [
      {
        "name": "debug-error",
        "title": "Debug Error Message",
        "description": "Analyze an error message and suggest fixes",
        "arguments": [
          {
            "name": "error_message",
            "description": "The error message to analyze",
            "required": true
          },
          {
            "name": "language",
            "description": "Programming language",
            "required": false
          }
        ]
      }
    ]
  }
}
```

### Get Prompt

Method: `prompts/get`

Retrieve the full prompt definition with its template.

**Request:**
```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "prompts/get",
  "params": {
    "name": "debug-error",
    "arguments": {
      "error_message": "TypeError: Cannot read property 'name' of undefined",
      "language": "JavaScript"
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
    "messages": [
      {
        "role": "user",
        "content": {
          "type": "text",
          "text": "I'm getting this error in my JavaScript code:\\n\\nTypeError: Cannot read property 'name' of undefined\\n\\nCan you help me understand what's causing this and how to fix it?"
        }
      }
    ]
  }
}
```

## Prompt Implementation Examples

### TypeScript Example

```typescript
import { Server } from "@modelcontextprotocol/sdk/server/index.js";

const server = new Server({
  name: "prompt-server",
  version: "1.0.0"
}, {
  capabilities: {
    prompts: {}
  }
});

// List available prompts
server.setRequestHandler("prompts/list", async () => {
  return {
    prompts: [
      {
        name: "code-review",
        title: "Code Review",
        description: "Perform a comprehensive code review",
        arguments: [
          {
            name: "code",
            description: "The code to review",
            required: true
          },
          {
            name: "language",
            description: "Programming language",
            required: true
          },
          {
            name: "focus_areas",
            description: "Specific areas to focus on",
            required: false
          }
        ]
      },
      {
        name: "generate-tests",
        title: "Generate Unit Tests",
        description: "Generate unit tests for a function",
        arguments: [
          {
            name: "function_code",
            description: "The function to test",
            required: true
          },
          {
            name: "framework",
            description: "Testing framework to use",
            required: false
          }
        ]
      }
    ]
  };
});

// Get prompt with arguments
server.setRequestHandler("prompts/get", async (request) => {
  const { name, arguments: args } = request.params;
  
  switch (name) {
    case "code-review":
      return {
        messages: [
          {
            role: "user",
            content: {
              type: "text",
              text: `Please review this ${args.language} code:

\`\`\`${args.language}
${args.code}
\`\`\`

${args.focus_areas ? `Focus on: ${args.focus_areas}` : "Provide a comprehensive review covering:"}
- Code quality and best practices
- Potential bugs or issues
- Performance considerations
- Security concerns
- Suggestions for improvement`
            }
          }
        ]
      };
      
    case "generate-tests":
      const framework = args.framework || "Jest";
      return {
        messages: [
          {
            role: "user",
            content: {
              type: "text",
              text: `Generate comprehensive unit tests for this function using ${framework}:

\`\`\`javascript
${args.function_code}
\`\`\`

Include:
- Happy path tests
- Edge cases
- Error scenarios
- Mock setup if needed`
            }
          }
        ]
      };
      
    default:
      throw new Error(`Unknown prompt: ${name}`);
  }
});
```

### Python Example

```python
from mcp.server import Server
from mcp.types import TextContent, UserMessage

server = Server("prompt-server")

@server.list_prompts()
async def list_prompts():
    """List available prompts."""
    return [
        {
            "name": "sql-query",
            "title": "SQL Query Generator",
            "description": "Generate SQL queries from natural language",
            "arguments": [
                {
                    "name": "description",
                    "description": "What data do you want to query?",
                    "required": True
                },
                {
                    "name": "schema",
                    "description": "Database schema information",
                    "required": False
                }
            ]
        },
        {
            "name": "api-docs",
            "title": "API Documentation",
            "description": "Generate API documentation",
            "arguments": [
                {
                    "name": "endpoint",
                    "description": "API endpoint details",
                    "required": True
                },
                {
                    "name": "format",
                    "description": "Documentation format (OpenAPI, Markdown)",
                    "required": False
                }
            ]
        }
    ]

@server.get_prompt()
async def get_prompt(name: str, arguments: dict):
    """Get a prompt with arguments."""
    if name == "sql-query":
        schema_info = arguments.get("schema", "")
        return {
            "messages": [
                UserMessage(
                    content=TextContent(
                        type="text",
                        text=f"""Generate a SQL query for: {arguments["description"]}

{f"Using this schema:\\n{schema_info}" if schema_info else "Assume a standard database schema."}

Requirements:
- Use standard SQL syntax
- Include appropriate JOINs if needed
- Add WHERE clauses for filtering
- Consider performance implications"""
                    )
                )
            ]
        }
    
    elif name == "api-docs":
        format_type = arguments.get("format", "Markdown")
        return {
            "messages": [
                UserMessage(
                    content=TextContent(
                        type="text",
                        text=f"""Generate {format_type} documentation for this API endpoint:

{arguments["endpoint"]}

Include:
- Endpoint description
- Request parameters
- Request/response examples
- Error codes
- Authentication requirements"""
                    )
                )
            ]
        }
    
    raise ValueError(f"Unknown prompt: {name}")
```

## Prompt Argument Types

Arguments can have various types and validation:

```json
{
  "arguments": [
    {
      "name": "temperature",
      "description": "Model temperature",
      "required": false,
      "type": "number",
      "minimum": 0,
      "maximum": 2
    },
    {
      "name": "style",
      "description": "Output style",
      "required": false,
      "type": "string",
      "enum": ["formal", "casual", "technical"]
    },
    {
      "name": "include_examples",
      "description": "Include examples",
      "required": false,
      "type": "boolean",
      "default": true
    }
  ]
}
```

## Multi-Message Prompts

Prompts can include multiple messages for complex interactions:

```json
{
  "messages": [
    {
      "role": "system",
      "content": {
        "type": "text",
        "text": "You are a helpful coding assistant."
      }
    },
    {
      "role": "user",
      "content": {
        "type": "text",
        "text": "Help me debug this code..."
      }
    },
    {
      "role": "assistant",
      "content": {
        "type": "text",
        "text": "I'll help you debug. Let me analyze..."
      }
    },
    {
      "role": "user",
      "content": {
        "type": "text",
        "text": "Here's the specific error..."
      }
    }
  ]
}
```

## Best Practices

1. **Clear Naming**: Use descriptive names that indicate the prompt's purpose
2. **Comprehensive Descriptions**: Help users understand when to use each prompt
3. **Flexible Arguments**: Make arguments optional when possible with good defaults
4. **Input Validation**: Validate argument values before using them
5. **Template Structure**: Design prompts that guide the model effectively
6. **Context Awareness**: Reference available resources and tools in prompts
7. **User Control**: Remember prompts are user-initiated, not automatic

## UI Integration Patterns

Prompts are typically exposed through:

- **Slash Commands**: `/debug-error`, `/code-review`
- **Command Palettes**: Searchable prompt lists
- **Context Menus**: Right-click options
- **Dedicated UI**: Buttons or forms for common prompts

## Dynamic Prompt Updates

If server capabilities include `listChanged: true`, servers can notify clients when prompts change:

```json
{
  "jsonrpc": "2.0",
  "method": "prompts/list_changed"
}
```

Clients should then re-fetch the prompt list to get updated information.
