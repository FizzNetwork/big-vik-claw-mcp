# Big Vik Claw MCP

<!-- mcp-name: io.github.FizzNetwork/big-vik-claw -->

Big Vik Claw (BVC) is FizzNetwork's desktop AI command centre. This connector puts BVC's tools, panels and plugins in front of any MCP client: Claude, ChatGPT, Gemini CLI, Grok and the rest.

The connector talks only to your own BVC on this machine, over its authenticated loopback bridge. Nothing is sent to a hosted FizzNetwork server.

## Get Big Vik Claw

Download BVC from https://claw.viktim.xyz and start it. The connector finds it by itself; while BVC is closed it shows one `bigvik_offline` tool and comes back as soon as BVC opens.

## Install

**Claude Desktop** - download `big-vik-claw-mcp-1.1.1.mcpb` from [Releases](https://github.com/FizzNetwork/big-vik-claw-mcp/releases) and open it.

**Claude Code**
```
/plugin marketplace add FizzNetwork/bigvik-claw-public
/plugin install big-vik-claw@fizznetwork-bvc
```

**Gemini CLI**
```
gemini extensions install https://github.com/FizzNetwork/big-vik-claw-mcp
```

**Any stdio MCP client**
```json
{ "mcpServers": { "big-vik-claw": { "command": "npx", "args": ["-y", "@fizznetwork/vik-mcp-server@1.1.1"] } } }
```

## Requirements

- Big Vik Claw running locally (Windows).
- Node.js 18 or newer.

## Security

The connector reads BVC's local bridge token at run time and talks to 127.0.0.1 only. No credentials or user files ship in this package. BVC tools can write files, run commands and post messages, so review each tool before you allow it. Never expose the BVC bridge to the internet.

## Links

- Website: https://claw.viktim.xyz
- Privacy: https://claw.viktim.xyz/privacy
- Terms: https://claw.viktim.xyz/terms
- Support: https://github.com/FizzNetwork/big-vik-claw-mcp/issues

MIT licensed. (c) FizzNetwork.xyz
