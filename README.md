# MCP Tools

This repository contains Model Context Protocol (MCP) servers, clients, and research tools.

## Components

- **MCP Chatbots**: Various chatbot implementations using MCP
- **Research Server**: arXiv paper search and research tools
- **MCP Servers**: Filesystem, research, and fetch servers

## Quick Start

1. Install dependencies:
```bash
# Using uv (recommended)
uv sync

# Or using pip
pip install -r requirements.txt
```

2. Configure MCP servers in `src/mcp/server_config.json`

3. Run MCP chatbot:
```bash
# Basic MCP chatbot
python src/mcp/mcp_chatbot_basic.py

# Multi-MCP chatbot
python src/mcp/mcp_chatbot_multimcp.py

# Research server
python src/mcp/research_server.py
```

## MCP Server Configuration

The `server_config.json` file defines available MCP servers:
- **filesystem**: File system operations
- **research**: arXiv paper search and research
- **fetch**: Web content fetching

## Environment Variables

```bash
ANTHROPIC_API_KEY=your-anthropic-api-key
```
