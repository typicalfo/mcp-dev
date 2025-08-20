# MCP Server Testing and Debugging

## MCP Inspector

The MCP Inspector is the primary tool for testing and debugging MCP servers during development.

### Installation

```bash
npm install -g @modelcontextprotocol/inspector
```

### Usage

```bash
# For Node.js servers
mcp-inspector node path/to/your/server.js

# For Python servers
mcp-inspector python path/to/your/server.py

# With custom arguments
mcp-inspector node server.js --arg1 value1 --arg2 value2
```

### Inspector Features

1. **Server Connection Pane**
   - Select transport type (stdio/http)
   - Configure command-line arguments
   - Set environment variables

2. **Resources Tab**
   - List all available resources
   - View resource metadata
   - Read resource contents
   - Test resource subscriptions

3. **Prompts Tab**
   - Display available prompts
   - Test prompts with custom arguments
   - Preview generated messages

4. **Tools Tab**
   - List available tools
   - View tool schemas
   - Execute tools with test inputs
   - Inspect execution results

5. **Notifications Pane**
   - View server logs
   - Monitor notifications
   - Track server state changes

## Debugging Strategies

### 1. Enable Verbose Logging

```typescript
const DEBUG = process.env.DEBUG === 'true';

function debugLog(...args: any[]) {
  if (DEBUG) {
    console.error('[DEBUG]', new Date().toISOString(), ...args);
  }
}

server.setRequestHandler("tools/call", async (request) => {
  debugLog('Tool call received:', request.params);
  
  try {
    const result = await executeTool(request.params);
    debugLog('Tool result:', result);
    return result;
  } catch (error) {
    debugLog('Tool error:', error);
    throw error;
  }
});
```

### 2. Request/Response Logging

```typescript
// Log all requests and responses
function createLoggingMiddleware(handler: Function) {
  return async (request: any) => {
    console.error('→ Request:', JSON.stringify(request, null, 2));
    
    try {
      const response = await handler(request);
      console.error('← Response:', JSON.stringify(response, null, 2));
      return response;
    } catch (error) {
      console.error('← Error:', error);
      throw error;
    }
  };
}

// Apply to all handlers
server.setRequestHandler("tools/list", 
  createLoggingMiddleware(toolsListHandler));
```

### 3. Development Mode

```typescript
class DevServer extends Server {
  constructor(config: any, options: any) {
    super(config, {
      ...options,
      developmentMode: true
    });
    
    // Add development helpers
    this.addDevTools();
  }
  
  private addDevTools() {
    // Add debug endpoints
    this.setRequestHandler("debug/state", async () => {
      return {
        uptime: process.uptime(),
        memory: process.memoryUsage(),
        connections: this.getActiveConnections()
      };
    });
    
    // Add test data generators
    this.setRequestHandler("debug/generate-test-data", async () => {
      return generateTestData();
    });
  }
}
```

## Unit Testing

### TypeScript with Vitest

```typescript
import { describe, it, expect, beforeEach } from 'vitest';
import { Server } from '@modelcontextprotocol/sdk/server/index.js';
import { TestTransport } from './test-utils';

describe('Weather Server', () => {
  let server: Server;
  let transport: TestTransport;
  
  beforeEach(() => {
    server = new Server({
      name: 'weather-server',
      version: '1.0.0'
    }, {
      capabilities: { tools: {} }
    });
    
    transport = new TestTransport();
    server.connect(transport);
  });
  
  describe('tools/list', () => {
    it('should return weather tools', async () => {
      const response = await transport.request({
        jsonrpc: '2.0',
        id: 1,
        method: 'tools/list',
        params: {}
      });
      
      expect(response.result.tools).toContainEqual({
        name: 'get_weather',
        title: 'Get Weather',
        description: expect.any(String),
        inputSchema: expect.any(Object)
      });
    });
  });
  
  describe('tools/call', () => {
    it('should fetch weather for valid location', async () => {
      const response = await transport.request({
        jsonrpc: '2.0',
        id: 2,
        method: 'tools/call',
        params: {
          name: 'get_weather',
          arguments: { location: 'San Francisco' }
        }
      });
      
      expect(response.result.content).toEqual([{
        type: 'text',
        text: expect.stringContaining('San Francisco')
      }]);
    });
    
    it('should handle invalid location', async () => {
      await expect(transport.request({
        jsonrpc: '2.0',
        id: 3,
        method: 'tools/call',
        params: {
          name: 'get_weather',
          arguments: { location: '' }
        }
      })).rejects.toThrow('Invalid location');
    });
  });
});
```

### Python with pytest

```python
import pytest
import asyncio
from mcp.server import Server
from mcp.server.session import ServerSession
from your_server import create_server

@pytest.fixture
async def server():
    """Create a test server instance."""
    return create_server()

@pytest.fixture
async def session(server):
    """Create a test session."""
    read_stream, write_stream = create_test_streams()
    async with ServerSession(server, read_stream, write_stream) as session:
        yield session

@pytest.mark.asyncio
async def test_list_tools(session):
    """Test listing available tools."""
    response = await session.handle_request({
        "jsonrpc": "2.0",
        "id": 1,
        "method": "tools/list",
        "params": {}
    })
    
    assert "result" in response
    assert "tools" in response["result"]
    assert len(response["result"]["tools"]) > 0
    
    tool = response["result"]["tools"][0]
    assert "name" in tool
    assert "description" in tool
    assert "inputSchema" in tool

@pytest.mark.asyncio
async def test_call_weather_tool(session):
    """Test calling the weather tool."""
    response = await session.handle_request({
        "jsonrpc": "2.0",
        "id": 2,
        "method": "tools/call",
        "params": {
            "name": "get_weather",
            "arguments": {"location": "London"}
        }
    })
    
    assert "result" in response
    assert "content" in response["result"]
    assert response["result"]["content"][0]["type"] == "text"
    assert "London" in response["result"]["content"][0]["text"]

@pytest.mark.asyncio
async def test_invalid_tool_call(session):
    """Test calling non-existent tool."""
    response = await session.handle_request({
        "jsonrpc": "2.0",
        "id": 3,
        "method": "tools/call",
        "params": {
            "name": "invalid_tool",
            "arguments": {}
        }
    })
    
    assert "error" in response
    assert response["error"]["code"] == -32004  # ToolNotFound
```

## Integration Testing

### Test Client Implementation

```typescript
class TestMCPClient {
  private server: Server;
  private transport: TestTransport;
  
  async connect(server: Server) {
    this.server = server;
    this.transport = new TestTransport();
    await server.connect(this.transport);
    
    // Initialize connection
    await this.transport.request({
      jsonrpc: '2.0',
      id: 1,
      method: 'initialize',
      params: {
        protocolVersion: '2025-06-18',
        capabilities: {},
        clientInfo: { name: 'test-client', version: '1.0.0' }
      }
    });
  }
  
  async listTools() {
    return this.transport.request({
      jsonrpc: '2.0',
      id: Date.now(),
      method: 'tools/list',
      params: {}
    });
  }
  
  async callTool(name: string, args: any) {
    return this.transport.request({
      jsonrpc: '2.0',
      id: Date.now(),
      method: 'tools/call',
      params: { name, arguments: args }
    });
  }
}

// Integration test
describe('Server Integration', () => {
  it('should handle complete workflow', async () => {
    const server = createServer();
    const client = new TestMCPClient();
    
    await client.connect(server);
    
    // List tools
    const tools = await client.listTools();
    expect(tools.result.tools).toHaveLength(3);
    
    // Call each tool
    for (const tool of tools.result.tools) {
      const result = await client.callTool(
        tool.name,
        generateTestArgs(tool.inputSchema)
      );
      expect(result.result.content).toBeDefined();
    }
  });
});
```

## Common Issues and Solutions

### 1. Connection Timeout

```typescript
// Add timeout handling
const INIT_TIMEOUT = 5000;

async function connectWithTimeout(transport: Transport) {
  const timeoutPromise = new Promise((_, reject) => {
    setTimeout(() => reject(new Error('Connection timeout')), INIT_TIMEOUT);
  });
  
  try {
    await Promise.race([
      server.connect(transport),
      timeoutPromise
    ]);
  } catch (error) {
    console.error('Failed to connect:', error);
    throw error;
  }
}
```

### 2. Memory Leaks

```typescript
// Track and clean up resources
class ResourceManager {
  private resources = new Set<any>();
  
  add(resource: any) {
    this.resources.add(resource);
  }
  
  remove(resource: any) {
    this.resources.delete(resource);
  }
  
  async cleanup() {
    for (const resource of this.resources) {
      if (resource.close) {
        await resource.close();
      }
    }
    this.resources.clear();
  }
}

const resources = new ResourceManager();

// Use in server
server.on('connection', (conn) => {
  resources.add(conn);
  conn.on('close', () => resources.remove(conn));
});

// Cleanup on shutdown
process.on('SIGTERM', async () => {
  await resources.cleanup();
  process.exit(0);
});
```

### 3. Debugging Transport Issues

```typescript
// Create transport wrapper for debugging
class DebugTransport {
  constructor(private transport: Transport) {}
  
  async send(message: any) {
    console.error('→ Transport send:', message);
    return this.transport.send(message);
  }
  
  async receive() {
    const message = await this.transport.receive();
    console.error('← Transport receive:', message);
    return message;
  }
}

// Use in development
const transport = new DebugTransport(new StdioTransport());
```

## Performance Profiling

```typescript
// Add performance monitoring
class PerformanceMonitor {
  private timings = new Map<string, number[]>();
  
  async measure<T>(name: string, fn: () => Promise<T>): Promise<T> {
    const start = performance.now();
    try {
      return await fn();
    } finally {
      const duration = performance.now() - start;
      
      if (!this.timings.has(name)) {
        this.timings.set(name, []);
      }
      this.timings.get(name)!.push(duration);
      
      if (duration > 1000) {
        console.warn(`Slow operation ${name}: ${duration}ms`);
      }
    }
  }
  
  getStats() {
    const stats: any = {};
    for (const [name, durations] of this.timings) {
      stats[name] = {
        count: durations.length,
        avg: durations.reduce((a, b) => a + b, 0) / durations.length,
        max: Math.max(...durations),
        min: Math.min(...durations)
      };
    }
    return stats;
  }
}

const monitor = new PerformanceMonitor();

// Use in handlers
server.setRequestHandler("tools/call", async (request) => {
  return monitor.measure(`tools.${request.params.name}`, async () => {
    return await executeTool(request.params);
  });
});
```

## Best Practices

1. **Start with the Inspector** - Always test basic functionality first
2. **Use structured logging** - Makes debugging much easier
3. **Write tests early** - Catch issues before they become problems
4. **Monitor performance** - Identify bottlenecks early
5. **Handle edge cases** - Test with invalid inputs
6. **Document known issues** - Help future developers
7. **Use development mode** - Add debug features for testing
