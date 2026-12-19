# superpower

Claude Code project configuration.

## MCP servers

### Perplexity

`.mcp.json` registers Perplexity's official remote MCP server as `perplexity`,
using the HTTP transport at `https://api.perplexity.ai/mcp`. It gives Claude
Code Perplexity's web search, research and reasoning tools.

The API key is never stored in the repo. `.mcp.json` only references it:

```json
"Authorization": "Bearer ${PERPLEXITY_API_KEY}"
```

Claude Code fills in `${PERPLEXITY_API_KEY}` from your environment when it
starts.

#### Setup

1. Create an API key at <https://www.perplexity.ai/account/api/keys>.
2. Set it in your environment before starting Claude Code. For example, add
   this line to `~/.zshrc` or `~/.bashrc` and open a new terminal:

   ```sh
   export PERPLEXITY_API_KEY="pplx-..."
   ```

   (`.env.example` lists the variable. If you keep it in a local `.env` file,
   that file is git-ignored, but you still need to load it into your shell,
   for example with `set -a; source .env; set +a`.)
3. Start Claude Code in this folder and approve the project's `perplexity`
   server when asked.
4. Run `/mcp` to check that `perplexity` shows as connected.

If `PERPLEXITY_API_KEY` is not set, Claude Code reports a missing environment
variable for this server and won't connect it.

**Alternative without an API key:** remove the `headers` block from
`.mcp.json`, then run `/mcp` in Claude Code and sign in to Perplexity in the
browser.

#### Keeping the key safe

- Never paste a real key into `.mcp.json`, the README, or any committed file.
- If a key is ever exposed (in a commit, chat or screenshot), revoke it on the
  Perplexity API keys page and create a new one.
