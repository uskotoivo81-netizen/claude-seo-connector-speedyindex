# Claude SEO connector: SpeedyIndex

SpeedyIndex is listed in the [Claude connectors directory](https://claude.ai/directory/connectors/speedyindex). This repository collects what you need to use it well: the no-code setup, prompt files you can paste into Claude, and a decision table for which requests spend tokens. The video walkthrough lives on the [SpeedyIndex Claude connector page](https://en.speedyindex.com/claude-connector/?utm_source=github-repo&utm_medium=referral&utm_campaign=claude_directory_dec26).

![Index check result in Claude](https://en.speedyindex.com/assets/img/claude-connector/claude-connector-index-check-result.webp)

## Contents

| File | What's inside |
|---|---|
| [`prompts/index-check.md`](prompts/index-check.md) | Index check and follow-up prompts |
| [`prompts/indexing.md`](prompts/indexing.md) | Sending not-indexed pages, drip feed |
| [`prompts/backlinks.md`](prompts/backlinks.md) | Donor page audit |
| [`prompts/rank-tracker.md`](prompts/rank-tracker.md) | Reading Rank Tracker projects and AI Overview citations |
| [`docs/cost-table.md`](docs/cost-table.md) | Which requests are free and which spend tokens |

## Setup (no code)

1. In Claude, click **+** in the message box, then **Plugins**.
2. Choose **Add or manage plugins**.
3. Search for **SpeedyIndex** and open it.
4. Click **Connect**.
5. Paste your API key from the SpeedyIndex dashboard (API section) and click **Connect**.
6. Claude shows **Connected to SpeedyIndex**.

On the first tool call Claude asks **Allow once** or **Always allow**.

Using Claude Code, Cursor or VS Code instead? The same server is at `https://mcp.speedyindex.com/mcp`; configs are on the [MCP setup page](https://en.speedyindex.com/mcp/).

## Facts worth knowing

- The connector is free. Tasks spend SpeedyIndex tokens; new accounts get 100 free tokens.
- Index checks: up to 10,000 URLs per task, Google, Yandex or Bing.
- Google indexing is pay-per-indexed: URLs not indexed by the check on day 7 are refunded automatically.
- Backlink checks return HTTP status, anchor, nofollow, Moz DA and spam score per donor page.
- The connector can't pay, create invoices, or delete projects and tasks.
- Our demo was recorded on Claude Free.

---

Claude is a trademark of Anthropic. SpeedyIndex is an independent service listed in the Claude connectors directory; it is not affiliated with or endorsed by Anthropic.
