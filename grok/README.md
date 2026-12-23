# Big Vik Claw for Grok Build

Drive the Big Vik Claw (BVC) desktop AI app from Grok Build: BVC's tools, panels and plugins over its authenticated local bridge.

Get BVC from https://claw.viktim.xyz and start it. While BVC is closed, the connector shows one `bigvik_offline` tool and comes back by itself when BVC opens.

The MCP server is the published npm package `@fizznetwork/vik-mcp-server` (pinned to 1.1.1, no dependencies, Node built-ins only). It talks to 127.0.0.1 only and reads BVC's bridge token at run time. BVC tools can write files, run commands and post messages, so review each tool before you allow it.

Requirements: Big Vik Claw running locally (Windows), Node.js 18+.

License: MIT. Privacy: https://claw.viktim.xyz/privacy - Terms: https://claw.viktim.xyz/terms - Support: https://github.com/FizzNetwork/big-vik-claw-mcp/issues
