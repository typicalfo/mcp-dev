# MCP Server Utilities

## Logging

MCP provides built-in logging capabilities that allow servers to emit structured log messages to clients.

### Log Levels

MCP supports standard log levels:

- `debug` - Detailed debugging information
- `info` - General informational messages
- `warning` - Warning messages
- `error` - Error messages (non-fatal)
- `critical` - Critical errors

### Logging Implementation

#### TypeScript Example

```typescript
server.sendLoggingMessage({
  level: "info",
  logger: "weather-server",
  data: {
    event: "request_received",
    location: "San Francisco",
    timestamp: new Date().toISOString()
  },
  message: "Weather request received for San Francisco"
});

// Error logging with stack trace
try {
  await fetchWeatherData(location);
} catch (error) {
  server.sendLoggingMessage({
    level: "error",
    logger: "weather-server",
    data: {
      error: error.message,
      stack: error.stack,
      location
    },
    message: `Failed to fetch weather for ${location}`
  });
}
```

#### Python Example

```python
await server.send_log_message(
    level="info",
    logger="weather-server",
    data={
        "event": "request_received",
        "location": "San Francisco",
        "timestamp": datetime.now().isoformat()
    },
    message="Weather request received for San Francisco"
)

# Error logging
try:
    data = await fetch_weather_data(location)
except Exception as e:
    await server.send_log_message(
        level="error",
        logger="weather-server",
        data={
            "error": str(e),
            "traceback": traceback.format_exc(),
            "location": location
        },
        message=f"Failed to fetch weather for {location}"
    )
```

### Logging Best Practices

1. **Use appropriate log levels**
2. **Include relevant context in data field**
3. **Keep messages concise and actionable**
4. **Don't log sensitive information**
5. **Rate limit log messages to avoid spam**

## Progress Notifications

For long-running operations, servers can send progress updates to keep clients informed.

### Progress Implementation

```typescript
// Start a long operation with progress
server.setRequestHandler("tools/call", async (request) => {
  const { name, arguments: args } = request.params;
  
  if (name === "process_large_dataset") {
    const totalItems = 1000;
    const progressToken = request.params.progressToken;
    
    for (let i = 0; i < totalItems; i += 100) {
      // Send progress update
      if (progressToken) {
        server.sendProgress({
          progressToken,
          progress: i,
          total: totalItems,
          message: `Processing items ${i} to ${i + 100}`
        });
      }
      
      // Process batch
      await processBatch(i, i + 100);
    }
    
    return {
      content: [{
        type: "text",
        text: `Processed ${totalItems} items successfully`
      }]
    };
  }
});
```

## Pagination

MCP supports pagination for list operations that may return large result sets.

### Implementing Pagination

```typescript
server.setRequestHandler("resources/list", async (request) => {
  const cursor = request.params.cursor;
  const pageSize = 50;
  
  // Parse cursor to get offset
  const offset = cursor ? parseInt(Buffer.from(cursor, 'base64').toString()) : 0;
  
  // Get paginated results
  const allResources = await getAllResources();
  const pageResources = allResources.slice(offset, offset + pageSize);
  
  // Create next cursor if more results exist
  const nextCursor = offset + pageSize < allResources.length
    ? Buffer.from((offset + pageSize).toString()).toString('base64')
    : undefined;
  
  return {
    resources: pageResources,
    nextCursor
  };
});
```

### Pagination Best Practices

1. **Use opaque cursors** - Don't expose internal implementation
2. **Consistent page sizes** - Keep pages reasonably sized
3. **Stable cursors** - Ensure cursors remain valid
4. **Handle invalid cursors** - Return clear errors

## Argument Completion

Servers can provide autocompletion for prompt and tool arguments.

### Completion Implementation

```typescript
server.setRequestHandler("completion/complete", async (request) => {
  const { ref, argument, value } = request.params;
  
  if (ref.type === "tool" && ref.name === "search_files") {
    if (argument === "path") {
      // Provide path completions
      const partialPath = value || "/";
      const suggestions = await getPathCompletions(partialPath);
      
      return {
        completion: {
          values: suggestions.map(path => ({
            value: path,
            description: `File: ${path}`
          }))
        }
      };
    }
  }
  
  return { completion: { values: [] } };
});
```

## Notifications

Servers can send notifications to clients about state changes.

### Resource Updates

```typescript
// Notify when resources change
async function onFileChanged(filePath: string) {
  await server.sendNotification({
    method: "notifications/resources/updated",
    params: {
      uri: `file://${filePath}`
    }
  });
}

// Notify when resource list changes
async function onFileAdded(filePath: string) {
  await server.sendNotification({
    method: "resources/list_changed"
  });
}
```

### Tool Updates

```typescript
// Notify when tools change
async function onToolsUpdated() {
  await server.sendNotification({
    method: "tools/list_changed"
  });
}
```

## Error Handling

MCP defines standard error codes:

```typescript
enum ErrorCode {
  // Standard JSON-RPC errors
  ParseError = -32700,
  InvalidRequest = -32600,
  MethodNotFound = -32601,
  InvalidParams = -32602,
  InternalError = -32603,
  
  // Custom MCP errors
  ResourceNotFound = -32001,
  ResourceAccessDenied = -32002,
  ToolExecutionError = -32003,
  ToolNotFound = -32004,
  PromptNotFound = -32005,
  InvalidCursor = -32006
}

// Usage
throw {
  code: ErrorCode.ResourceNotFound,
  message: "Resource not found",
  data: { uri: request.params.uri }
};
```

## Rate Limiting

Implement rate limiting to prevent abuse:

```typescript
class RateLimiter {
  private requests = new Map<string, number[]>();
  private maxRequests = 100;
  private windowMs = 60000; // 1 minute
  
  check(clientId: string): boolean {
    const now = Date.now();
    const requests = this.requests.get(clientId) || [];
    
    // Remove old requests
    const validRequests = requests.filter(
      time => now - time < this.windowMs
    );
    
    if (validRequests.length >= this.maxRequests) {
      return false;
    }
    
    validRequests.push(now);
    this.requests.set(clientId, validRequests);
    return true;
  }
}

const rateLimiter = new RateLimiter();

server.setRequestHandler("tools/call", async (request, context) => {
  if (!rateLimiter.check(context.clientId)) {
    throw {
      code: -32000,
      message: "Rate limit exceeded",
      data: { retryAfter: 60 }
    };
  }
  
  // Process request...
});
```

## Caching

Implement caching for expensive operations:

```typescript
class ResourceCache {
  private cache = new Map<string, {
    data: any;
    timestamp: number;
  }>();
  private ttl = 300000; // 5 minutes
  
  async get(key: string, fetcher: () => Promise<any>): Promise<any> {
    const cached = this.cache.get(key);
    const now = Date.now();
    
    if (cached && now - cached.timestamp < this.ttl) {
      return cached.data;
    }
    
    const data = await fetcher();
    this.cache.set(key, { data, timestamp: now });
    return data;
  }
  
  invalidate(key: string) {
    this.cache.delete(key);
  }
}

const cache = new ResourceCache();

server.setRequestHandler("resources/read", async (request) => {
  const { uri } = request.params;
  
  const content = await cache.get(uri, async () => {
    return await readResourceFromDisk(uri);
  });
  
  return { contents: [content] };
});
```

## Monitoring and Metrics

Track server performance:

```typescript
class ServerMetrics {
  private metrics = {
    requests: 0,
    errors: 0,
    latency: [] as number[],
    toolCalls: new Map<string, number>()
  };
  
  recordRequest(method: string, duration: number, error?: boolean) {
    this.metrics.requests++;
    if (error) this.metrics.errors++;
    this.metrics.latency.push(duration);
    
    if (method === "tools/call") {
      const tool = /* extract tool name */;
      const count = this.metrics.toolCalls.get(tool) || 0;
      this.metrics.toolCalls.set(tool, count + 1);
    }
  }
  
  getStats() {
    const avgLatency = this.metrics.latency.reduce((a, b) => a + b, 0) / this.metrics.latency.length;
    
    return {
      totalRequests: this.metrics.requests,
      errorRate: this.metrics.errors / this.metrics.requests,
      averageLatency: avgLatency,
      toolUsage: Object.fromEntries(this.metrics.toolCalls)
    };
  }
}

const metrics = new ServerMetrics();

// Wrap handlers with metrics
function withMetrics(handler: Function) {
  return async (request: any) => {
    const start = Date.now();
    try {
      const result = await handler(request);
      metrics.recordRequest(request.method, Date.now() - start);
      return result;
    } catch (error) {
      metrics.recordRequest(request.method, Date.now() - start, true);
      throw error;
    }
  };
}

server.setRequestHandler("tools/call", withMetrics(toolHandler));
```

## Security Utilities

### Input Validation

```typescript
import { z } from 'zod';

// Define schemas for validation
const toolCallSchema = z.object({
  name: z.string().min(1).max(100),
  arguments: z.record(z.unknown())
});

server.setRequestHandler("tools/call", async (request) => {
  // Validate input
  const validatedParams = toolCallSchema.parse(request.params);
  
  // Process with validated data
  return await executeTool(validatedParams.name, validatedParams.arguments);
});
```

### Sanitization

```typescript
function sanitizePath(path: string): string {
  // Remove dangerous patterns
  return path
    .replace(/\.\./g, '')  // No directory traversal
    .replace(/^\/+/, '')   // No absolute paths
    .replace(/[^\w\-\/\.]/g, ''); // Only safe characters
}

server.setRequestHandler("resources/read", async (request) => {
  const safePath = sanitizePath(request.params.uri);
  // Use sanitized path...
});
```

## Best Practices Summary

1. **Always validate inputs** before processing
2. **Implement proper error handling** with meaningful messages
3. **Use structured logging** for debugging
4. **Add rate limiting** to prevent abuse
5. **Cache expensive operations** to improve performance
6. **Monitor server health** with metrics
7. **Send progress updates** for long operations
8. **Use pagination** for large result sets
9. **Implement graceful shutdown** handling
10. **Keep security in mind** at all times
