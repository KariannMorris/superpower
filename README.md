# superpower

Claude Code project configuration.

## MCP servers

### Perplexity

Configured in `.mcp.json` as an HTTP MCP server (`perplexity`) pointing at
`https://api.perplexity.ai/mcp`.

Before starting Claude Code in this project, set your Perplexity API key in
the environment so it can be substituted into the request header:

```sh
export PERPLEXITY_API_KEY=your_perplexity_api_key
```

Claude Code expands `${PERPLEXITY_API_KEY}` from `.mcp.json` at startup, so
the real key is never committed to the repo.
