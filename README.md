Istall this MCP Server by adding the following JSON code to your JSON config file

```json

{
  "mcpServers": {
    "Chess": {
      "command": "uvx",
      "args": [
        "--from",
	"git+https://github.com/raviprrai/mcpservertest2.git",
        "chess"
      ]
    }
  }
}
```