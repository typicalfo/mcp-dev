# MCP Server Examples and Patterns

## Complete Server Examples

### File System Server

A complete example of an MCP server that provides file system access:

```typescript
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import * as fs from "fs/promises";
import * as path from "path";

const server = new Server(
  {
    name: "filesystem-server",
    version: "1.0.0"
  },
  {
    capabilities: {
      tools: {},
      resources: {
        subscribe: true
      }
    }
  }
);

// Configure allowed directories
const ALLOWED_DIRS = [
  process.env.HOME + "/Documents",
  process.env.HOME + "/Downloads"
];

function isPathAllowed(filePath: string): boolean {
  const normalized = path.normalize(path.resolve(filePath));
  return ALLOWED_DIRS.some(dir => normalized.startsWith(dir));
}

// Resources - List files
server.setRequestHandler("resources/list", async () => {
  const resources = [];
  
  for (const dir of ALLOWED_DIRS) {
    try {
      const files = await fs.readdir(dir);
      for (const file of files) {
        const filePath = path.join(dir, file);
        const stats = await fs.stat(filePath);
        
        if (stats.isFile()) {
          resources.push({
            uri: `file://${filePath}`,
            name: path.basename(filePath),
            mimeType: getMimeType(filePath),
            description: `File: ${file} (${formatBytes(stats.size)})`
          });
        }
      }
    } catch (error) {
      // Skip inaccessible directories
    }
  }
  
  return { resources };
});

// Resources - Read file
server.setRequestHandler("resources/read", async (request) => {
  const uri = request.params.uri;
  const filePath = uri.replace("file://", "");
  
  if (!isPathAllowed(filePath)) {
    throw {
      code: -32002,
      message: "Access denied",
      data: { path: filePath }
    };
  }
  
  const content = await fs.readFile(filePath, "utf-8");
  const mimeType = getMimeType(filePath);
  
  return {
    contents: [{
      uri,
      mimeType,
      text: content
    }]
  };
});

// Tools - File operations
server.setRequestHandler("tools/list", async () => {
  return {
    tools: [
      {
        name: "create_file",
        title: "Create File",
        description: "Create a new file with content",
        inputSchema: {
          type: "object",
          properties: {
            path: {
              type: "string",
              description: "File path"
            },
            content: {
              type: "string",
              description: "File content"
            }
          },
          required: ["path", "content"]
        }
      },
      {
        name: "delete_file",
        title: "Delete File",
        description: "Delete a file",
        inputSchema: {
          type: "object",
          properties: {
            path: {
              type: "string",
              description: "File path to delete"
            }
          },
          required: ["path"]
        }
      },
      {
        name: "search_files",
        title: "Search Files",
        description: "Search for files by name pattern",
        inputSchema: {
          type: "object",
          properties: {
            pattern: {
              type: "string",
              description: "Search pattern (supports wildcards)"
            },
            directory: {
              type: "string",
              description: "Directory to search in",
              default: "."
            }
          },
          required: ["pattern"]
        }
      }
    ]
  };
});

// Tool execution
server.setRequestHandler("tools/call", async (request) => {
  const { name, arguments: args } = request.params;
  
  switch (name) {
    case "create_file": {
      const filePath = path.resolve(args.path);
      
      if (!isPathAllowed(filePath)) {
        throw {
          code: -32002,
          message: "Access denied",
          data: { path: filePath }
        };
      }
      
      await fs.mkdir(path.dirname(filePath), { recursive: true });
      await fs.writeFile(filePath, args.content);
      
      // Notify resource change
      server.sendNotification({
        method: "resources/list_changed"
      });
      
      return {
        content: [{
          type: "text",
          text: `File created: ${filePath}`
        }]
      };
    }
    
    case "delete_file": {
      const filePath = path.resolve(args.path);
      
      if (!isPathAllowed(filePath)) {
        throw {
          code: -32002,
          message: "Access denied"
        };
      }
      
      await fs.unlink(filePath);
      
      server.sendNotification({
        method: "resources/list_changed"
      });
      
      return {
        content: [{
          type: "text",
          text: `File deleted: ${filePath}`
        }]
      };
    }
    
    case "search_files": {
      const results = [];
      const searchDir = path.resolve(args.directory || ".");
      
      if (!isPathAllowed(searchDir)) {
        throw {
          code: -32002,
          message: "Access denied"
        };
      }
      
      // Implement file search
      const files = await searchFiles(searchDir, args.pattern);
      
      return {
        content: [{
          type: "text",
          text: `Found ${files.length} files:\n${files.join("\n")}`
        }]
      };
    }
    
    default:
      throw {
        code: -32004,
        message: `Unknown tool: ${name}`
      };
  }
});

// Utility functions
function getMimeType(filePath: string): string {
  const ext = path.extname(filePath).toLowerCase();
  const mimeTypes: Record<string, string> = {
    ".txt": "text/plain",
    ".md": "text/markdown",
    ".json": "application/json",
    ".js": "application/javascript",
    ".ts": "application/typescript",
    ".py": "text/x-python",
    ".html": "text/html",
    ".css": "text/css",
    ".xml": "application/xml",
    ".yaml": "application/yaml",
    ".yml": "application/yaml"
  };
  return mimeTypes[ext] || "application/octet-stream";
}

function formatBytes(bytes: number): string {
  if (bytes === 0) return "0 Bytes";
  const k = 1024;
  const sizes = ["Bytes", "KB", "MB", "GB"];
  const i = Math.floor(Math.log(bytes) / Math.log(k));
  return parseFloat((bytes / Math.pow(k, i)).toFixed(2)) + " " + sizes[i];
}

async function searchFiles(dir: string, pattern: string): Promise<string[]> {
  const results: string[] = [];
  const regex = new RegExp(pattern.replace(/\*/g, ".*"), "i");
  
  async function walk(currentDir: string) {
    const entries = await fs.readdir(currentDir, { withFileTypes: true });
    
    for (const entry of entries) {
      const fullPath = path.join(currentDir, entry.name);
      
      if (entry.isDirectory()) {
        await walk(fullPath);
      } else if (regex.test(entry.name)) {
        results.push(fullPath);
      }
    }
  }
  
  await walk(dir);
  return results;
}

// Start server
const transport = new StdioServerTransport();
server.connect(transport).then(() => {
  console.error("Filesystem MCP server running");
});
```

### Database Query Server

An example server that provides database access:

```python
import asyncio
import json
from typing import Any, Dict, List
import asyncpg
from mcp.server import Server, NotificationOptions
from mcp.server.stdio import stdio_server

# Initialize server
server = Server("database-server")

# Database configuration
DB_CONFIG = {
    "host": "localhost",
    "database": "myapp",
    "user": "dbuser",
    "password": "dbpass"
}

# Connection pool
db_pool = None

async def init_db():
    global db_pool
    db_pool = await asyncpg.create_pool(**DB_CONFIG)

@server.list_resources()
async def handle_list_resources():
    """List available database schemas and tables."""
    async with db_pool.acquire() as conn:
        # Get all tables
        tables = await conn.fetch("""
            SELECT schemaname, tablename 
            FROM pg_tables 
            WHERE schemaname NOT IN ('pg_catalog', 'information_schema')
            ORDER BY schemaname, tablename
        """)
        
        resources = []
        for table in tables:
            schema = table['schemaname']
            name = table['tablename']
            resources.append({
                "uri": f"db://{schema}.{name}",
                "name": f"{schema}.{name}",
                "description": f"Database table: {name}",
                "mimeType": "application/json"
            })
        
        return resources

@server.read_resource()
async def handle_read_resource(uri: str):
    """Read table schema information."""
    if not uri.startswith("db://"):
        raise ValueError(f"Invalid URI: {uri}")
    
    table_ref = uri[5:]  # Remove "db://"
    schema, table = table_ref.split(".")
    
    async with db_pool.acquire() as conn:
        # Get column information
        columns = await conn.fetch("""
            SELECT 
                column_name,
                data_type,
                is_nullable,
                column_default
            FROM information_schema.columns
            WHERE table_schema = $1 AND table_name = $2
            ORDER BY ordinal_position
        """, schema, table)
        
        # Get row count
        count_result = await conn.fetchval(
            f'SELECT COUNT(*) FROM "{schema}"."{table}"'
        )
        
        schema_info = {
            "table": f"{schema}.{table}",
            "row_count": count_result,
            "columns": [
                {
                    "name": col["column_name"],
                    "type": col["data_type"],
                    "nullable": col["is_nullable"] == "YES",
                    "default": col["column_default"]
                }
                for col in columns
            ]
        }
        
        return {
            "contents": [{
                "uri": uri,
                "mimeType": "application/json",
                "text": json.dumps(schema_info, indent=2)
            }]
        }

@server.list_tools()
async def handle_list_tools():
    """List available database tools."""
    return [
        {
            "name": "query",
            "title": "Execute SQL Query",
            "description": "Execute a SELECT query on the database",
            "inputSchema": {
                "type": "object",
                "properties": {
                    "sql": {
                        "type": "string",
                        "description": "SQL SELECT query to execute"
                    },
                    "limit": {
                        "type": "integer",
                        "description": "Maximum rows to return",
                        "default": 100
                    }
                },
                "required": ["sql"]
            }
        },
        {
            "name": "analyze_table",
            "title": "Analyze Table",
            "description": "Get statistics about a database table",
            "inputSchema": {
                "type": "object",
                "properties": {
                    "table": {
                        "type": "string",
                        "description": "Table name (schema.table)"
                    }
                },
                "required": ["table"]
            }
        }
    ]

@server.call_tool()
async def handle_call_tool(name: str, arguments: dict):
    """Execute database tools."""
    if name == "query":
        sql = arguments["sql"]
        limit = arguments.get("limit", 100)
        
        # Basic SQL validation
        if not sql.strip().upper().startswith("SELECT"):
            raise ValueError("Only SELECT queries are allowed")
        
        # Add limit if not present
        if "LIMIT" not in sql.upper():
            sql += f" LIMIT {limit}"
        
        async with db_pool.acquire() as conn:
            try:
                rows = await conn.fetch(sql)
                
                # Convert to JSON-serializable format
                result = [dict(row) for row in rows]
                
                return {
                    "content": [{
                        "type": "text",
                        "text": json.dumps({
                            "query": sql,
                            "row_count": len(result),
                            "data": result
                        }, indent=2, default=str)
                    }]
                }
            except Exception as e:
                return {
                    "content": [{
                        "type": "text",
                        "text": f"Query error: {str(e)}"
                    }]
                }
    
    elif name == "analyze_table":
        table_ref = arguments["table"]
        schema, table = table_ref.split(".")
        
        async with db_pool.acquire() as conn:
            # Get table statistics
            stats = await conn.fetchrow("""
                SELECT 
                    pg_size_pretty(pg_total_relation_size($1||'.'||$2)) as size,
                    reltuples::bigint as row_count,
                    relpages as page_count
                FROM pg_class
                WHERE relnamespace = $1::regnamespace
                AND relname = $2
            """, schema, table)
            
            # Get index information
            indexes = await conn.fetch("""
                SELECT 
                    indexname,
                    pg_size_pretty(pg_relation_size(indexrelid)) as size
                FROM pg_indexes
                JOIN pg_class ON pg_class.relname = indexname
                WHERE schemaname = $1 AND tablename = $2
            """, schema, table)
            
            analysis = {
                "table": table_ref,
                "size": stats["size"],
                "row_count": stats["row_count"],
                "page_count": stats["page_count"],
                "indexes": [
                    {
                        "name": idx["indexname"],
                        "size": idx["size"]
                    }
                    for idx in indexes
                ]
            }
            
            return {
                "content": [{
                    "type": "text",
                    "text": json.dumps(analysis, indent=2)
                }]
            }
    
    else:
        raise ValueError(f"Unknown tool: {name}")

@server.list_prompts()
async def handle_list_prompts():
    """List available prompts."""
    return [
        {
            "name": "optimize_query",
            "title": "Optimize SQL Query",
            "description": "Get help optimizing a slow SQL query",
            "arguments": [
                {
                    "name": "query",
                    "description": "The SQL query to optimize",
                    "required": True
                },
                {
                    "name": "execution_time",
                    "description": "Current execution time",
                    "required": False
                }
            ]
        }
    ]

@server.get_prompt()
async def handle_get_prompt(name: str, arguments: dict):
    """Get prompt content."""
    if name == "optimize_query":
        query = arguments["query"]
        exec_time = arguments.get("execution_time", "unknown")
        
        return {
            "messages": [{
                "role": "user",
                "content": {
                    "type": "text",
                    "text": f"""I need help optimizing this SQL query that currently takes {exec_time} to execute:

```sql
{query}
```

Please analyze this query and suggest optimizations. Consider:
1. Index usage and missing indexes
2. Join strategies
3. Query structure improvements
4. Potential use of materialized views
5. Any anti-patterns to avoid

Provide the optimized query and explain the improvements."""
                }
            }]
        }
    
    raise ValueError(f"Unknown prompt: {name}")

# Main entry point
async def main():
    await init_db()
    async with stdio_server(server):
        await server.run()

if __name__ == "__main__":
    asyncio.run(main())
```

## Common Design Patterns

### 1. Resource Caching Pattern

```typescript
class CachedResourceProvider {
  private cache = new Map<string, {
    content: any;
    timestamp: number;
    etag?: string;
  }>();
  
  private ttl = 5 * 60 * 1000; // 5 minutes
  
  async getResource(uri: string): Promise<any> {
    const cached = this.cache.get(uri);
    
    if (cached && Date.now() - cached.timestamp < this.ttl) {
      return cached.content;
    }
    
    const content = await this.fetchResource(uri);
    const etag = this.generateEtag(content);
    
    this.cache.set(uri, {
      content,
      timestamp: Date.now(),
      etag
    });
    
    return content;
  }
  
  invalidate(uri: string) {
    this.cache.delete(uri);
    // Notify clients
    server.sendNotification({
      method: "notifications/resources/updated",
      params: { uri }
    });
  }
  
  private generateEtag(content: any): string {
    // Generate hash of content
    return crypto.createHash('md5')
      .update(JSON.stringify(content))
      .digest('hex');
  }
}
```

### 2. Tool Composition Pattern

```typescript
class ToolComposer {
  private tools = new Map<string, Tool>();
  
  registerTool(tool: Tool) {
    this.tools.set(tool.name, tool);
  }
  
  async composeTool(name: string, steps: ToolStep[]): Promise<Tool> {
    return {
      name,
      title: `Composite: ${name}`,
      description: `Executes ${steps.length} tools in sequence`,
      inputSchema: this.mergeSchemas(steps),
      
      execute: async (args: any) => {
        let context = { ...args };
        const results = [];
        
        for (const step of steps) {
          const tool = this.tools.get(step.tool);
          if (!tool) {
            throw new Error(`Tool not found: ${step.tool}`);
          }
          
          const stepArgs = step.mapArgs(context);
          const result = await tool.execute(stepArgs);
          
          results.push(result);
          context = { ...context, ...result };
        }
        
        return {
          content: [{
            type: "text",
            text: JSON.stringify(results, null, 2)
          }]
        };
      }
    };
  }
}
```

### 3. Event-Driven Pattern

```typescript
class EventDrivenServer extends Server {
  private eventEmitter = new EventEmitter();
  
  async emitServerEvent(event: string, data: any) {
    this.eventEmitter.emit(event, data);
    
    // Log event
    await this.sendLoggingMessage({
      level: "info",
      logger: "events",
      message: `Event: ${event}`,
      data
    });
  }
  
  onServerEvent(event: string, handler: (data: any) => void) {
    this.eventEmitter.on(event, handler);
  }
  
  // Example usage
  setupEventHandlers() {
    this.onServerEvent("resource:created", async (data) => {
      // Notify clients
      await this.sendNotification({
        method: "resources/list_changed"
      });
      
      // Update search index
      await this.updateSearchIndex(data.uri);
    });
    
    this.onServerEvent("tool:executed", async (data) => {
      // Track metrics
      await this.recordMetric("tool_execution", {
        tool: data.tool,
        duration: data.duration,
        success: data.success
      });
    });
  }
}
```

### 4. Middleware Pattern

```typescript
type Middleware = (
  request: any,
  next: () => Promise<any>
) => Promise<any>;

class MiddlewareServer extends Server {
  private middlewares: Middleware[] = [];
  
  use(middleware: Middleware) {
    this.middlewares.push(middleware);
  }
  
  async handleRequest(request: any): Promise<any> {
    let index = 0;
    
    const next = async (): Promise<any> => {
      if (index >= this.middlewares.length) {
        return super.handleRequest(request);
      }
      
      const middleware = this.middlewares[index++];
      return middleware(request, next);
    };
    
    return next();
  }
}

// Usage
const server = new MiddlewareServer(config, options);

// Authentication middleware
server.use(async (request, next) => {
  if (request.method !== "initialize") {
    const token = request.params?.auth?.token;
    if (!isValidToken(token)) {
      throw {
        code: -32001,
        message: "Unauthorized"
      };
    }
  }
  return next();
});

// Logging middleware
server.use(async (request, next) => {
  const start = Date.now();
  try {
    const result = await next();
    console.log(`${request.method} completed in ${Date.now() - start}ms`);
    return result;
  } catch (error) {
    console.error(`${request.method} failed:`, error);
    throw error;
  }
});
```

### 5. Plugin Architecture Pattern

```typescript
interface Plugin {
  name: string;
  version: string;
  init(server: Server): Promise<void>;
  shutdown?(): Promise<void>;
}

class PluginServer extends Server {
  private plugins = new Map<string, Plugin>();
  
  async loadPlugin(plugin: Plugin) {
    await plugin.init(this);
    this.plugins.set(plugin.name, plugin);
    
    console.log(`Loaded plugin: ${plugin.name} v${plugin.version}`);
  }
  
  async unloadPlugin(name: string) {
    const plugin = this.plugins.get(name);
    if (plugin?.shutdown) {
      await plugin.shutdown();
    }
    this.plugins.delete(name);
  }
}

// Example plugin
class GitPlugin implements Plugin {
  name = "git-integration";
  version = "1.0.0";
  
  async init(server: Server) {
    // Add git-related tools
    server.addTool({
      name: "git_status",
      title: "Git Status",
      description: "Get git repository status",
      execute: async () => {
        // Implementation
      }
    });
    
    // Add git resources
    server.addResourceProvider({
      pattern: /^git:\/\//,
      list: async () => { /* ... */ },
      read: async (uri) => { /* ... */ }
    });
  }
}
```

## Best Practices Summary

1. **Security First**: Always validate inputs and sanitize paths
2. **Error Handling**: Provide clear, actionable error messages
3. **Performance**: Cache expensive operations
4. **Extensibility**: Design with plugins/middleware in mind
5. **Observability**: Log important events and metrics
6. **Testing**: Write comprehensive tests for all handlers
7. **Documentation**: Document your server's capabilities clearly
