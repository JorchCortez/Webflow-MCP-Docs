# Webflow MCP Setup Guide

This project contains the configuration and setup instructions for connecting Webflow's Model Context Protocol (MCP) server with Cursor IDE.

## What is Webflow MCP?

The Webflow MCP allows AI assistants to interact directly with Webflow's APIs, enabling you to:
- Manage Webflow sites and collections
- Create and update CMS items
- Publish content to live sites
- Manage components and pages
- Access design system elements

## Prerequisites

- **Cursor IDE** installed
- **Node.js** (version 16 or higher)
- **Webflow API Token** with appropriate permissions
- **macOS/Linux** (Windows users may need different paths)

## Setup Instructions

### 1. Get Your Webflow API Token

1. Open Webflow and click your profile icon
2. Go to **Settings** → **Security** tab
3. Scroll to **Personal access tokens**
4. Click **Generate new token**
5. Ensure you have permissions for **"File content"** and **"Dev resources"**
6. Copy the generated token

### 2. Install Webflow MCP Server

```bash
npm install -g webflow-mcp-server
```

### 3. Configure Cursor MCP

1. Open **Cursor Settings**
2. Go to **Tools & Integrations** → **MCP**
3. Add the configuration from `.cursor/mcp.json` or `~/.cursor/mcp.json`

**Local Configuration** (`.cursor/mcp.json`):
```json
{
  "mcpServers": {
    "webflow": {
      "command": "/Users/[YOUR-USERNAME]/.volta/bin/node",
      "args": ["/Users/[YOUR-USERNAME]/.volta/tools/image/packages/webflow-mcp-server/lib/node_modules/webflow-mcp-server/dist/index.js"],
      "env": {
        "WEBFLOW_TOKEN": "YOUR_WEBFLOW_TOKEN_HERE"
      }
    }
  }
}
```

**Global Configuration** (`~/.cursor/mcp.json`):
```json
{
  "mcpServers": {
    "webflow": {
      "command": "/Users/[YOUR-USERNAME]/.volta/bin/node",
      "args": ["/Users/[YOUR-USERNAME]/.volta/tools/image/packages/webflow-mcp-server/lib/node_modules/webflow-mcp-server/dist/index.js"],
      "env": {
        "WEBFLOW_TOKEN": "YOUR_WEBFLOW_TOKEN_HERE"
      }
    }
  }
}
```

### 4. Find Your Paths

If you need to find your specific paths:

```bash
# Find Node.js path
which node

# Find webflow-mcp-server installation
find ~/.volta -name "*webflow*" 2>/dev/null
# or
find /usr/local -name "*webflow*" 2>/dev/null
```

### 5. Restart Cursor

Completely quit and restart Cursor for MCP changes to take effect.

## Managing the MCP Server

### Turn On MCP Server (Manual Testing)

To manually test if the server works:

```bash
# Set environment variable and run server
WEBFLOW_TOKEN=your_token_here /Users/[USERNAME]/.volta/bin/node /path/to/webflow-mcp-server/dist/index.js
```

### Turn Off MCP Server

To stop any running MCP servers:

```bash
# Kill all webflow-mcp-server processes
pkill -f "webflow-mcp-server"

# Or find and kill specific processes
ps aux | grep webflow
kill [PROCESS_ID]
```

### Check MCP Server Status

```bash
# Check if MCP server is running
ps aux | grep webflow

# Test Webflow API connection
curl -H "Authorization: Bearer YOUR_TOKEN" https://api.webflow.com/v2/sites | head -5
```

## Usage Examples

Once configured, you can use natural language commands in Cursor:

```
"List all my Webflow sites"
"Show me the collections in site [site-id]"
"Create a new CMS collection called 'Blog Posts'"
"Add a new blog post with title 'Hello World'"
"Publish the latest changes to my site"
```

## Troubleshooting

### Common Issues

**1. "No tools found" Error**
- Ensure you've restarted Cursor completely
- Check that paths in configuration are correct
- Verify the webflow-mcp-server is installed globally

**2. NPX Issues**
- Use direct node paths instead of `npx` commands
- This is a known issue with Cursor on macOS

**3. Permission Errors**
- Verify your Webflow token has correct permissions
- Check that Figma files are accessible to your account

**4. Environment Variable Issues**
- Use the `env` section in MCP config instead of command-line env vars
- Ensure token is properly formatted

### Debug Commands

```bash
# Verify npm global packages
npm list -g --depth=0

# Check node version
node --version

# Test webflow API directly
curl -H "Authorization: Bearer YOUR_TOKEN" https://api.webflow.com/v2/sites

# Check MCP server installation
ls -la ~/.volta/bin/webflow-mcp-server
```

### Path Variations

Depending on your Node.js installation method:

**Volta (as used in this setup)**:
```
Node: /Users/[USERNAME]/.volta/bin/node
Server: /Users/[USERNAME]/.volta/tools/image/packages/webflow-mcp-server/lib/node_modules/webflow-mcp-server/dist/index.js
```

**Homebrew**:
```
Node: /opt/homebrew/bin/node
Server: /opt/homebrew/lib/node_modules/webflow-mcp-server/dist/index.js
```

**NVM**:
```
Node: /Users/[USERNAME]/.nvm/versions/node/[VERSION]/bin/node
Server: /Users/[USERNAME]/.nvm/versions/node/[VERSION]/lib/node_modules/webflow-mcp-server/dist/index.js
```

## Configuration Files

- **Local**: `.cursor/mcp.json` (project-specific)
- **Global**: `~/.cursor/mcp.json` (all projects)

Local configuration takes precedence over global configuration.

## Security Notes

- Keep your Webflow API token secure
- Don't commit tokens to version control
- Consider using environment variables for production setups
- Regularly rotate API tokens

## Resources

- [Webflow API Documentation](https://developers.webflow.com/)
- [Model Context Protocol Specification](https://modelcontextprotocol.io/)
- [Cursor MCP Documentation](https://docs.cursor.com/)
- [Webflow MCP Server on npm](https://www.npmjs.com/package/webflow-mcp-server)

## Support

If you encounter issues:
1. Check the troubleshooting section above
2. Verify your configuration matches the working examples
3. Test API connectivity independently
4. Restart Cursor completely
5. Check Cursor's output logs for error messages
