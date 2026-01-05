# mcp-mysql-php
This is a rudimentary MCP server in PHP to access a localhost MySQL database.

Installation in Antigravity :
1. Save the server.php file in the root folder of your local web server.
2. In the Antigravity sidebar Agent view, on the top right corner, next to the close icon, click on "..." / "Additional options" icon and then "MCP servers".
3. Click on "Manage MCP servers".
4. Click on "View raw config".
5. In the mcp_config.json file paste this:
{
  "mcpServers": {
    "mysql-database": {
      "serverUrl": "http://localhost/server.php",
      "transport": "http"
    }
  }
}
6. Next to the "view raw config" button, click on the "Refresh" button.
7. You should now see the "mysql-database" MCP server enabled.
8. You can then ask the agent to check something in your database to confirm the connection works.
