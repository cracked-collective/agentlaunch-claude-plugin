# AgentLaunch for Claude Code

AgentLaunch gets software products named in ChatGPT, Claude, Gemini, Perplexity and Grok answers
and ranked on Google. This plugin connects Claude Code to your AgentLaunch account so you can
check AI answers, research keywords, review drafts and approve articles from the terminal.

It adds:

- the AgentLaunch MCP server (`https://api.agentlaun.ch/growth/mcp`, 33 tools), signed in with
  OAuth, so no API key is stored in any file;
- three skills that chain those tools into routine jobs.

You need an AgentLaunch account with a Starter, Growth or Scale plan (or its free trial). See
[agentlaun.ch](https://www.agentlaun.ch).

## Install

In Claude Code:

```
/plugin marketplace add cracked-collective/agentlaunch-claude-plugin
/plugin install agentlaunch@agentlaunch
```

Or from your shell:

```bash
claude plugin marketplace add cracked-collective/agentlaunch-claude-plugin
claude plugin install agentlaunch@agentlaunch
```

## Sign in

1. Run `/mcp` in Claude Code.
2. Pick `plugin:agentlaunch:agentlaunch` and choose Authenticate.
3. Your browser opens an AgentLaunch page. Sign in if asked, check that the return address is
   `localhost` or `127.0.0.1`, and click Allow.

To disconnect later, open Settings, API and agents, Connected apps in your AgentLaunch dashboard
and click Disconnect.

Then try: "List my AgentLaunch sites."

## Skills

| Command | What it does | Changes anything? |
|---|---|---|
| `/agentlaunch:weekly-review [site]` | This week's AI answers per engine, Google ranking moves, drafts waiting for approval and anything that failed. | No, read only |
| `/agentlaunch:fix-wrong-facts [site]` | Lists what AI assistants get wrong about your product, where each claim likely comes from, and a fix for each. | Only the fixes you pick |
| `/agentlaunch:approve-ready [site]` | Walks through drafts waiting for approval with a summary and checks for each, then approves, edits or rejects the ones you name. | Only the drafts you name |

Claude may also start `weekly-review` and `fix-wrong-facts` on its own when you ask a matching
question. `approve-ready` only runs when you type it.

Claude Code asks for your permission the first time each AgentLaunch tool runs. The write tools
(approve, reject, edit, create) change your data, so read what they will do before allowing them.

## Tools

The 33 tools cover:

- **AI answers**: visibility per engine, competitors named, wrong facts, buyer questions, citations
- **Keywords and competitors**: keyword list, topic map, competitor keyword and backlink gaps
- **Rankings**: Google positions with weekly history, Google Search Console data
- **Articles**: list, read, plan, edit, approve, reject, retry, mark published
- **Refreshing pages**: suggestions for existing pages, rewrites to approve or discard
- **Settings and health**: approval mode, autopilot, articles per month, site audit, change log,
  background tasks

Full reference: [agentlaun.ch/docs/mcp-tools](https://www.agentlaun.ch/docs/mcp-tools/).

## Example prompts

- "Which competitors does Perplexity name instead of us, and for which questions?"
- "Which tracked keywords dropped on Google since last week?"
- "Plan an article for 'best changelog tool for startups' but don't start writing yet."
- "What did AgentLaunch change on the site this month, and did clicks go up afterwards?"

## Using an API key instead

If you'd rather not sign in through the browser, create a key that starts with `rlg_` under
Settings, API and agents, and add the server yourself instead of using this plugin:

```bash
claude mcp add --transport http agentlaunch https://api.agentlaun.ch/growth/mcp \
  --header "Authorization: Bearer rlg_your_key_here"
```

## Links

- Setup docs: https://www.agentlaun.ch/docs/mcp/
- Privacy policy: https://www.agentlaun.ch/privacy/
- Terms: https://www.agentlaun.ch/terms/
- Support: support@agentlaun.ch

## License

MIT for the files in this repository. The AgentLaunch service is covered by its
[terms](https://www.agentlaun.ch/terms/).
