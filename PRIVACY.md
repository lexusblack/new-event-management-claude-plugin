# New Event Management Claude Plugin Privacy Notice

Last updated: December 9, 2026

This notice covers the New Event Management plugin bundle for Claude and its connection to the NEW MCP server at `https://mcp.newsystems.pl/mcp`.

## Data processed

When you use the plugin, Claude sends the MCP server the arguments needed for the requested tool, such as event, employee, equipment, customer, rental, or task details. These may include names and other personal data already present in your NEW workspace. The MCP server checks your OAuth identity, workspace, and existing NEW permissions for each request.

The plugin package has no separate database. The MCP integration does not keep a separate copy of Claude tool-call request or response payloads after processing them. When you confirm a write operation, NEW saves the resulting business record and related operation history in your own NEW workspace under the retention practices that apply to that workspace. Those records can contain personal data.

Claude processes the conversation and tool results as part of the Anthropic service and under Anthropic's own terms and privacy practices. The plugin is configured to call the declared NEW MCP server; it does not configure another external service.

## Access and control

Access follows the signed-in NEW account's permissions. Do not include information in a prompt that you are not authorized to use in NEW. To ask about the NEW integration or this notice, contact [info@newsystems.pl](mailto:info@newsystems.pl).

This integration is intended for business users and is not intended for users under 18.
