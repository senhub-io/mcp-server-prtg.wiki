**MCP Server PRTG** is a [Model Context Protocol (MCP)](https://modelcontextprotocol.io) server that exposes PRTG monitoring data through a standardized API. It enables LLMs (like Claude) to query sensor status, analyze alerts, and generate reports on your monitoring infrastructure in real-time.

## Prerequisites

**MCP Server PRTG** requires access to:
1. **PRTG Data Exporter** - PostgreSQL database (`prtg_data_exporter`) for sensor status and configuration
2. **PRTG Core Server** - API v2 (optional, for historical metrics and channel data)

### Deployment Options

```mermaid
graph TB
    A["🖥️ MCP Clients<br/>(Claude Desktop, Cursor, etc.)"]
    B["🔌 MCP Server PRTG<br/>(Go Binary)"]
    C["🗄️ PRTG Data Exporter<br/>(PostgreSQL 17)"]
    D["📊 PRTG Core Server<br/>(API v2)"]

    A -->|"🔐 HTTPS/TLS<br/>Bearer Auth"| B
    B -->|"📡 PostgreSQL<br/>Port 5432"| C
    B -.->|"📈 API v2 (optional)<br/>Port 1616"| D

    style A fill:#667eea,stroke:#764ba2,stroke-width:3px,color:#fff
    style B fill:#f093fb,stroke:#f5576c,stroke-width:4px,color:#fff
    style C fill:#4facfe,stroke:#00f2fe,stroke-width:3px,color:#fff
    style D fill:#43e97b,stroke:#38f9d7,stroke-width:2px,color:#fff,stroke-dasharray: 5 5
```

**Option A: Co-located (Recommended)**
- Install MCP Server PRTG on the same Windows server as PRTG Data Exporter
- Best performance with local PostgreSQL access
- No network latency

**Option B: Remote Deployment**
- Install MCP Server PRTG on any server (Linux, macOS, Windows)
- Requires network access to PostgreSQL (port 5432) and PRTG API v2 (port 1616)

## Key Features

- 🔌 **Streamable HTTP Transport** - Modern MCP protocol with HTTP SSE streaming
- 🛠️ **15 MCP Tools** - 12 PostgreSQL tools + 3 PRTG API v2 tools
- 🔐 **Bearer Token Authentication** (RFC 6750)
- 🔒 **TLS/HTTPS Support** with automatic certificate generation
- 🪟 **Windows Service** - Easy installation and management
- 📝 **File Logging** with rotation
- 🔄 **Hot-reload** configuration
- 💻 **Multi-platform** - Windows, Linux, macOS

## Getting Started

Follow the guides in order:

1. **[📥 Installation](INSTALLATION)** - Download and install the server
2. **[⚙️ Configuration](CONFIGURATION)** - Configure database and PRTG API access
3. **[🖥️ Claude Desktop Setup](CLAUDE_DESKTOP_CONFIG)** - Connect Claude Desktop to the server
4. **[🚀 Usage Guide](USAGE)** - Learn how to use MCP tools with Claude
5. **[🔧 Available Tools](TOOLS)** - Complete reference of all 15 MCP tools

## Support

- 📖 **Documentation**: Browse the wiki sections on the left
- 🐛 **Issues**: [GitHub Issues](https://github.com/senhub-io/mcp-server-prtg/issues)
- 💬 **Discussions**: [GitHub Discussions](https://github.com/senhub-io/mcp-server-prtg/discussions)
- 📦 **Releases**: [GitHub Releases](https://github.com/senhub-io/mcp-server-prtg/releases)

## License

MIT License - See [LICENSE](https://github.com/senhub-io/mcp-server-prtg/blob/main/LICENSE) for details.
