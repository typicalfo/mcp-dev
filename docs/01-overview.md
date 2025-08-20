# MCP Server Development Overview

## What is MCP?

The Model Context Protocol (MCP) is an open protocol that standardizes how applications provide context to large language models (LLMs). Think of MCP like a USB-C port for AI applications - it provides a standardized way to connect AI models to different data sources and tools.

## Core Concepts

### Architecture

MCP follows a client-server architecture where:

- **MCP Host**: The AI application that coordinates and manages one or multiple MCP clients
- **MCP Client**: A component that maintains a connection to an MCP server and obtains context
- **MCP Server**: A program that provides context to MCP clients

### Protocol Layers

MCP consists of two main layers:

1. **Data Layer**: Implements JSON-RPC 2.0 based exchange protocol
   - Lifecycle management
   - Server features (tools, resources, prompts)
   - Client features (sampling, elicitation, logging)
   - Utility features (notifications, progress tracking)

2. **Transport Layer**: Manages communication channels
   - **Stdio transport**: Uses standard input/output streams for local process communication
   - **Streamable HTTP transport**: Uses HTTP POST for remote server communication

### Server Primitives

MCP servers can expose three core primitives:

1. **Tools**: Executable functions that AI applications can invoke (e.g., file operations, API calls)
2. **Resources**: Data sources that provide contextual information (e.g., file contents, database records)
3. **Prompts**: Reusable templates that help structure interactions with language models

## Control Hierarchy

| Primitive | Control                | Description                                        | Example                         |
|-----------|------------------------|----------------------------------------------------|---------------------------------|
| Prompts   | User-controlled        | Interactive templates invoked by user choice       | Slash commands, menu options    |
| Resources | Application-controlled | Contextual data attached and managed by the client | File contents, git history      |
| Tools     | Model-controlled       | Functions exposed to the LLM to take actions       | API POST requests, file writing |

## Key Features

- **Stateful protocol** requiring lifecycle management
- **Capability negotiation** between clients and servers
- **Dynamic discovery** of available primitives
- **Support for notifications** and real-time updates
- **Pagination support** for large result sets
- **Built-in logging** and error handling

## Getting Started

To build an MCP server, you'll need to:

1. Choose an SDK (TypeScript, Python, Go, etc.)
2. Implement the server lifecycle (initialization, capability declaration)
3. Define and expose your primitives (tools, resources, prompts)
4. Handle transport connections
5. Test with the MCP Inspector

The following documents will guide you through each aspect of MCP server development.
