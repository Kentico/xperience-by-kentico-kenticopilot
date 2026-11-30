# MCP server setup

This plugin uses the MCP servers listed below. Add them to your AI coding assistant.

| Server | Provides | Status |
|---|---|---|
| [Kentico Docs MCP server](https://docs.kentico.com/x/mcp_server_xp) | Search and retrieval over the official Xperience by Kentico documentation | Required |
| [Kentico Management MCP server](https://docs.kentico.com/x/configure_management_mcp_xp) | Read access to the Event log and channels of a running application | Optional, used by `security-advisory-review` |

Documentation lookups cover the changelog entries, security advisories, update guides, and Continuous Deployment guidance that a target version depends on. The Management server lets `security-advisory-review` check the Event log for signs of exploitation. Without it, the review lists those checks for you to do yourself.

The Management server also requires changes to the application itself, and is intended for local development only. Follow the steps in the [product documentation](https://docs.kentico.com/x/configure_management_mcp_xp).

In assistants that read a workspace configuration file, the definitions go in `.mcp.json` at your workspace root. Create the file if it doesn't exist:

```json
{
  "mcpServers": {
    "kentico.docs.mcp": {
      "type": "http",
      "url": "https://docs.kentico.com/mcp"
    },
    "xperience-management-mcp": {
      "type": "stdio",
      "command": "npx",
      "args": ["@kentico/management-api-mcp@latest"],
      "env": {
        "MANAGEMENT_API_URL": "http://localhost:<YourAppPort>/kentico-api/management",
        "MANAGEMENT_API_SECRET": "<YourSecretValue>"
      }
    }
  }
}
```

Omit the `xperience-management-mcp` entry if you don't use `security-advisory-review` with the Event log.

Plugin installation does not create this configuration. See [Check the usage requirements](../../docs/Usage-Guide.md#check-the-usage-requirements) in the usage guide.

These are standard HTTP and stdio MCP servers. For the equivalent configuration and its location, see your assistant's MCP documentation.
