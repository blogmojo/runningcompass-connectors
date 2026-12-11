# RunningCompass connectors

Find running and endurance events and retrieve their public details with the [RunningCompass](https://www.runningcompass.com/) MCP server. The server requires no RunningCompass account or API key. The connectors provide read-only access: they cannot register participants, make payments, or manage accounts.

## ChatGPT and Codex plugin

[Download the current plugin ZIP](https://raw.githubusercontent.com/blogmojo/runningcompass-connectors/main/downloads/runningcompass-chatgpt-plugin.zip). No public ChatGPT directory submission has been made. At the last check, OpenAI's developer identity verification blocked the plugin upload.

SHA-256: `69ff7ead647ef398aead9fa1a1cb16299439231b90162a6e18d0a94ab9e96def`

## Gemini CLI

```sh
gemini extensions install https://github.com/blogmojo/runningcompass-connectors
```

Restart Gemini CLI after installation. Use `/mcp` to see the server and its tools. For example, ask it to find running events in Hamburg or compare the Berlin and Frankfurt marathons.

## Kiro Power

In Kiro's Powers panel, select **Add Custom Power**, choose the option to import a power from a repository URL, enter `https://github.com/blogmojo/runningcompass-connectors`, and select **Install**. Older Kiro versions call this option **Import power from GitHub**.

## Google Antigravity

Open `~/.gemini/config/mcp_config.json` for global settings or `.agents/mcp_config.json` for the workspace. The following is a complete example for a new file. For an existing file, merge only the `runningcompass` entry into its `mcpServers` object (create that object if it does not exist), keeping all other servers and settings:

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

In the Cline VS Code extension, open **MCP Servers**, select **Remote Servers**, and add `https://mcp.runningcompass.com/mcp` with the **Streamable HTTP** transport. To edit the extension's settings JSON instead, open **MCP Servers** > **Configure** > **Configure MCP Servers**.

The Cline CLI uses `~/.cline/data/settings/cline_mcp_settings.json` unless `CLINE_MCP_SETTINGS_PATH` overrides it. The following is a complete example for a new settings file. For an existing file, merge only the `runningcompass` entry into its `mcpServers` object (create that object if it does not exist), keeping all other servers and settings:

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
