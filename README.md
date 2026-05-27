# claude-fetch-mcp

Let Claude read any webpage by URL - no API key, no billing, 10-minute setup.

## What this is

Claude can't open websites by default. If you paste a link, he sees text - not the page behind it.

This setup adds the fetch MCP server to Claude Code. Once connected, Claude can read any public webpage you give him - job listings, documentation, articles, GitHub repos - and answer questions based on what's actually there.

## What you'll need

- [Claude Code](https://claude.ai/code) installed and running
- Homebrew (install at [brew.sh](https://brew.sh) if you don't have it)
- macOS (tested on macOS 14+)

## Setup (10 minutes)

### Step 1 - Install uv

The fetch server is a Python package. `uvx` runs Python packages the same way `npx` runs Node packages - downloads and executes without a manual install step.

```bash
brew install uv
```

Verify it worked:

```bash
uvx --version
```

You should see something like `uv 0.11.x`.

### Step 2 - Test the fetch server

This downloads the server and its dependencies (~100MB on first run, cached after):

```bash
uvx mcp-server-fetch --help
```

If you see a help message, the server works.

> **Common mistake:** There is no `@modelcontextprotocol/server-fetch` on npm. The fetch server is Python-only. Use `uvx`, not `npx`.

### Step 3 - Open your MCP config

```bash
open ~/.claude/mcp.json
```

If the file doesn't exist yet:

```bash
mkdir -p ~/.claude && touch ~/.claude/mcp.json
```

### Step 4 - Add the fetch server

Paste this into `mcp.json`. If you already have other servers configured, add the `fetch` block inside your existing `mcpServers` object.

```json
{
  "mcpServers": {
    "fetch": {
      "command": "uvx",
      "args": ["mcp-server-fetch"]
    }
  }
}
```

### Step 5 - Restart Claude Code

The MCP config is only read at startup. In VS Code:

```
Cmd+Shift+P > Developer: Reload Window
```

Or quit and reopen Claude Code entirely.

### Step 6 - Verify it's connected

Open a new chat and try:

```
read this page: https://github.com/anthropics/anthropic-sdk-python
```

If Claude summarizes the page contents, it's working.

## How to use it

```
read this page: [URL]
summarize: [URL]
what does this page say about [topic]: [URL]
open and give me the key points: [URL]
```

### Most common use cases

**Adapt resume to a job listing:**
```
read this job listing and tell me which requirements match my experience: [URL]
```

**Read documentation:**
```
read the setup guide here and walk me through it: [URL]
```

**Summarize a long article:**
```
summarize this in 5 bullet points: [URL]
```

## What works / what doesn't

| Works well | Limitations |
|---|---|
| Public webpages, articles, blogs | Sites requiring login - not accessible |
| GitHub repos and README files | Instagram - requires authorization |
| Official documentation | YouTube - returns metadata only, not transcript |
| Job listings on most platforms | Some sites actively block bots |
| Wikipedia, news sites, forums | PDFs may render as raw text |

## Troubleshooting

**Problem:** `uvx: command not found`

**Fix:** Install uv via Homebrew:
```bash
brew install uv
```
Then restart your terminal.

---

**Problem:** `fetch` doesn't appear in Claude's available tools after reload

**Fix:** Check that your `mcp.json` is valid JSON. Validate with:
```bash
cat ~/.claude/mcp.json | python3 -m json.tool
```

---

**Problem:** First request is very slow

**Fix:** Normal behavior. The first run downloads Python 3.10 + ~45 dependencies (~100MB total). After that, everything runs from cache and responds in under a second.

---

**Problem:** Claude says he can't access a site

**Fix:** The site either requires login, blocks automated access, or is behind a paywall. This is a platform restriction, not a setup issue. Try a different source for the same information.

## Pair it with DuckDuckGo search MCP

Fetch reads one specific URL. To find the right URL first, combine it with [claude-duckduckgo-search-mcp](https://github.com/jayco2610/claude-duckduckgo-search-mcp).

Workflow:
1. DuckDuckGo search finds relevant links on any topic
2. Fetch reads the specific page you want
3. Claude answers with real, current content from the source

## Contributing

Issues and PRs welcome - especially for Windows/Linux setup notes or additional use case examples.

## License

MIT
