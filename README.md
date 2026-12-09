# New Event Management

Use New Event Management with Claude to find events and operational information in a signed-in NEW workspace. The plugin provides workflow guidance for searching events, employees, equipment, customers, rentals, vehicles, vacations, and tasks, checking availability, and preparing supported changes.

## Connect

Add or open the New Event Management plugin and connect its MCP server through the OAuth sign-in flow. The plugin uses the remote server at https://mcp.newsystems.pl/mcp. Sign in with your own NEW account; the server enforces that account's existing permissions and workspace access.

## Use it

Ask Claude to find an event, check employee or equipment availability, review event staffing, or prepare an operation. Claude resolves matching NEW records, asks when a name or event section is ambiguous, and follows NEW's native preview and confirmation process before saving a change. For event tasks, specify the event section; if it is missing, Claude asks which section to use.

## Data

The plugin sends requests and the minimum context needed for each tool call to the declared NEW MCP server. The plugin files contain no API key or user credential and have no separate data store. NEW handles access checks and stores business records and operation history under its own policies. The plugin does not configure any other third-party connector.

## Privacy

See the [plugin privacy notice](PRIVACY.md) for what the Claude integration processes and where confirmed NEW changes are stored.

## Support

For help with the NEW service, contact [info@newsystems.pl](mailto:info@newsystems.pl) or visit the [New Event Management website](https://neweventmanagement.pl/).

## Source and documentation

The plugin source and setup information are available in the [GitHub repository](https://github.com/lexusblack/new-event-management-claude-plugin).
