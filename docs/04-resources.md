# MCP Server Resources

## Overview

Resources are structured data or content that provide additional context to the model. They are application-controlled, meaning the client application manages when and how resources are attached to conversations.

## Resource Structure

Each resource consists of:

- **URI**: Unique identifier for the resource
- **Name**: Human-readable name
- **Description**: Optional explanation of the resource
- **MIME Type**: Optional content type
- **Contents**: The actual resource data

## Protocol Operations

### Resources List

Method: `resources/list`

Discover available resources from the server.

**Request:**
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "resources/list"
}
```

**Response:**
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "resources": [
      {
        "uri": "file:///project/README.md",
        "name": "Project README",
        "description": "Main project documentation",
        "mimeType": "text/markdown"
      },
      {
        "uri": "db://users/schema",
        "name": "User Database Schema",
        "description": "Schema for the users table"
      }
    ]
  }
}
```

### Resource Reading

Method: `resources/read`

Retrieve the contents of a specific resource.

**Request:**
```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "resources/read",
  "params": {
    "uri": "file:///project/README.md"
  }
}
```

**Response:**
```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "contents": [
      {
        "uri": "file:///project/README.md",
        "mimeType": "text/markdown",
        "text": "# My Project\n\nThis is the project documentation..."
      }
    ]
  }
}
```

## Resource Implementation Examples

### TypeScript Example

```typescript
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { promises as fs } from 'fs';
import path from 'path';

const server = new Server({
  name: "file-server",
  version: "1.0.0"
}, {
  capabilities: {
    resources: {}
  }
});

// List available resources
server.setRequestHandler("resources/list", async () => {
  return {
    resources: [
      {
        uri: "file:///config.json",
        name: "Configuration",
        description: "Application configuration file",
        mimeType: "application/json"
      },
      {
        uri: "file:///logs/latest.log",
        name: "Latest Logs",
        description: "Most recent application logs",
        mimeType: "text/plain"
      }
    ]
  };
});

// Read resource contents
server.setRequestHandler("resources/read", async (request) => {
  const uri = request.params.uri;
  
  if (uri.startsWith("file://")) {
    const filePath = uri.slice(7); // Remove 'file://'
    
    try {
      const content = await fs.readFile(filePath, 'utf-8');
      const mimeType = getMimeType(filePath);
      
      return {
        contents: [
          {
            uri: uri,
            mimeType: mimeType,
            text: content
          }
        ]
      };
    } catch (error) {
      throw new Error(`Failed to read resource: ${error.message}`);
    }
  }
  
  throw new Error(`Unsupported URI scheme: ${uri}`);
});

function getMimeType(filePath: string): string {
  const ext = path.extname(filePath).toLowerCase();
  const mimeTypes = {
    '.json': 'application/json',
    '.md': 'text/markdown',
    '.txt': 'text/plain',
    '.log': 'text/plain',
    '.xml': 'application/xml',
    '.yaml': 'application/yaml',
    '.yml': 'application/yaml'
  };
  return mimeTypes[ext] || 'text/plain';
}
```

### Python Example

```python
from mcp.server import Server
import aiofiles
import mimetypes
from pathlib import Path

server = Server("file-server")

@server.list_resources()
async def list_resources():
    """List available resources."""
    return [
        {
            "uri": "file:///config.json",
            "name": "Configuration",
            "description": "Application configuration file",
            "mimeType": "application/json"
        },
        {
            "uri": "file:///data/users.csv",
            "name": "User Data",
            "description": "Exported user data",
            "mimeType": "text/csv"
        }
    ]

@server.read_resource()
async def read_resource(uri: str):
    """Read resource contents."""
    if uri.startswith("file://"):
        file_path = uri[7:]  # Remove 'file://'
        
        try:
            async with aiofiles.open(file_path, 'r') as f:
                content = await f.read()
            
            mime_type, _ = mimetypes.guess_type(file_path)
            if not mime_type:
                mime_type = "text/plain"
            
            return {
                "contents": [
                    {
                        "uri": uri,
                        "mimeType": mime_type,
                        "text": content
                    }
                ]
            }
        except Exception as e:
            raise ValueError(f"Failed to read resource: {str(e)}")
    
    raise ValueError(f"Unsupported URI scheme: {uri}")
```

## Resource URI Schemes

Common URI schemes for resources:

- `file://` - Local filesystem resources
- `http://` or `https://` - Web resources
- `db://` - Database resources
- `api://` - API endpoints
- Custom schemes for domain-specific resources

## Resource Templates

Resources can be dynamic using templates:

```json
{
  "uri": "db://users/{userId}",
  "name": "User Profile",
  "description": "User profile data",
  "uriTemplate": {
    "variables": {
      "userId": {
        "description": "The user's ID",
        "required": true
      }
    }
  }
}
```

## Resource Subscriptions

If the server supports subscriptions (`subscribe` capability), clients can watch for resource changes:

**Subscribe Request:**
```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "resources/subscribe",
  "params": {
    "uri": "file:///logs/latest.log"
  }
}
```

**Update Notification:**
```json
{
  "jsonrpc": "2.0",
  "method": "notifications/resources/updated",
  "params": {
    "uri": "file:///logs/latest.log"
  }
}
```

## Best Practices

1. **Meaningful URIs**: Use clear, hierarchical URI structures
2. **Appropriate MIME Types**: Always specify correct MIME types
3. **Efficient Loading**: Implement pagination for large resources
4. **Caching**: Cache frequently accessed resources
5. **Access Control**: Validate permissions before exposing resources
6. **Error Handling**: Provide clear error messages for missing resources
7. **Resource Freshness**: Include timestamps or version information when relevant

## Content Types

Resources can return different content types:

### Text Content
```json
{
  "uri": "file:///doc.txt",
  "mimeType": "text/plain",
  "text": "Document contents..."
}
```

### Binary Content
```json
{
  "uri": "file:///image.png",
  "mimeType": "image/png",
  "blob": "base64-encoded-data"
}
```

### Multiple Contents
Resources can return multiple content items:

```json
{
  "contents": [
    {
      "uri": "db://report/summary",
      "mimeType": "text/plain",
      "text": "Executive Summary..."
    },
    {
      "uri": "db://report/chart",
      "mimeType": "image/png",
      "blob": "base64-encoded-chart"
    }
  ]
}
```
