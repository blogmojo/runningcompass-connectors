# RunningCompass connectors

Find running and endurance events and retrieve their public details with the RunningCompass MCP server. The server requires no RunningCompass account or API key. The connectors provide read-only access: they cannot register participants, make payments, or manage accounts.

## Gemini CLI

```sh
gemini extensions install https://github.com/blogmojo/runningcompass-connectors
```

Restart Gemini CLI after installation. Use `/mcp` to see the server and its tools. For example, ask it to find running events in Hamburg or compare the Berlin and Frankfurt marathons.

## Kiro Power

In Kiro's Powers panel, select **Add Custom Power**, choose the option to import a power from a repository URL, enter `https://github.com/blogmojo/runningcompass-connectors`, and select **Install**. Older Kiro versions call this option **Import power from GitHub**.

## Google Antigravity

Add this entry to the existing `mcpServers` object in `~/.gemini/config/mcp_config.json` or the project-level `.agents/mcp_config.json`:

```json
{
  "mcpServers": {
    "runningcompass": {
      "serverUrl": "https://mcp.runningcompass.com/mcp"
    }
  }
}
```

## Cline

In Cline, open **MCP Servers** and use **Remote Servers** to add `https://mcp.runningcompass.com/mcp` with the **Streamable HTTP** transport. Alternatively, add the following under `mcpServers` in Cline's MCP settings:

```json
{
  "mcpServers": {
    "runningcompass": {
      "type": "streamableHttp",
      "url": "https://mcp.runningcompass.com/mcp"
    }
  }
}
```

The `search_events` tool searches the public catalogue; `get_event` retrieves event details. Dates, fees and registration information can change. Check the organizer before making plans.

[Support](https://mcp.runningcompass.com/support) · [Privacy notice](https://mcp.runningcompass.com/privacy) · [Terms](https://mcp.runningcompass.com/terms) · [Imprint](https://www.runningcompass.com/en/imprint)

The [MIT license](LICENSE) covers the distribution files in this repository. It does not license the hosted service or its event catalogue, which are governed by the terms and applicable source rights. The icon includes a compass from Phosphor Icons; its [MIT license](assets/phosphor-LICENSE.txt) is included.

This project is maintained by RunningCompass. Google, Gemini, Kiro and Cline are trademarks of their respective owners.
