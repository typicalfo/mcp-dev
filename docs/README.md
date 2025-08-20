# MCP Server Development Documentation

This collection contains comprehensive documentation for developing Model Context Protocol (MCP) servers. The documents are organized to guide you from basic concepts through advanced implementation patterns.

## Table of Contents

### 1. [Overview](01-overview.md)
Introduction to MCP, core concepts, architecture, and server primitives.

### 2. [Lifecycle and Protocol](02-lifecycle-protocol.md)
Detailed explanation of the MCP protocol, lifecycle phases, capability negotiation, and best practices.

### 3. [Tools](03-tools.md)
How to implement tools - executable functions that AI applications can invoke.

### 4. [Resources](04-resources.md)
How to expose resources - structured data that provides context to AI models.

### 5. [Prompts](05-prompts.md)
How to create prompts - reusable templates for structuring AI interactions.

### 6. [Transport Layer](06-transport.md)
Understanding and implementing stdio and HTTP transports for client-server communication.

### 7. [SDKs and Implementation](07-sdks-implementation.md)
Getting started with official SDKs in TypeScript, Python, Go, and other languages.

### 8. [Utilities](08-utilities.md)
Server utilities including logging, progress notifications, pagination, error handling, and more.

### 9. [Testing and Debugging](09-testing-debugging.md)
Using the MCP Inspector, debugging strategies, unit testing, and troubleshooting.

### 10. [Examples and Patterns](10-examples-patterns.md)
Complete server examples and common design patterns for MCP server development.

## Quick Start

1. Choose your preferred SDK (TypeScript, Python, Go, etc.)
2. Read the [Overview](01-overview.md) to understand core concepts
3. Follow the [SDKs and Implementation](07-sdks-implementation.md) guide to set up your project
4. Use the [MCP Inspector](09-testing-debugging.md) to test your server
5. Refer to [Examples and Patterns](10-examples-patterns.md) for inspiration

## Key Resources

- **MCP Specification**: https://modelcontextprotocol.io/specification/latest
- **Official SDKs**: https://github.com/modelcontextprotocol
- **MCP Inspector**: https://github.com/modelcontextprotocol/inspector
- **Example Servers**: https://github.com/modelcontextprotocol/servers

## Protocol Version

These documents are based on MCP protocol version `2025-06-18`.

## Contributing

This documentation was extracted and organized from the official MCP website. For updates or corrections, please refer to the official MCP documentation at https://modelcontextprotocol.io/
