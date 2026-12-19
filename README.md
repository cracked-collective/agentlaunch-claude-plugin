# AgentLaunch for Claude Code

AgentLaunch gets software products named in ChatGPT, Claude, Gemini, Perplexity and Grok answers
and ranked on Google. This plugin connects Claude Code to your AgentLaunch account so you can
check AI answers, research keywords, review drafts and approve articles without leaving Claude Code.

You need an AgentLaunch account with a Starter, Growth or Scale plan, or its 7-day free trial.

## What it adds

- The AgentLaunch MCP server with 33 tools. You sign in through your browser, so no API key is
  stored in any file.
- Three skills that chain those tools into routine jobs.

## Sign in

1. In Claude Code, open the MCP server list and pick AgentLaunch.
2. Choose Authenticate. Your browser opens an AgentLaunch page.
3. Sign in if asked, check that it says you are going back to an app on this computer, and click
   Allow.

You can disconnect at any time in your AgentLaunch dashboard under Settings, API and agents,
Connected apps.

## Skills

| Skill | What it does | Changes anything? |
|---|---|---|
| weekly-review | This week's AI answers per engine, Google ranking moves, drafts waiting for approval and anything that failed. | No, read only |
| fix-wrong-facts | Lists what AI assistants get wrong about your product, where each claim likely comes from, and a fix for each. | Only the fixes you pick |
| approve-ready | Walks through drafts waiting for approval with a summary and checks for each, then approves, edits or rejects the ones you name. | Only the drafts you name |

Claude may start weekly-review and fix-wrong-facts on its own when you ask a matching question.
approve-ready only runs when you start it yourself.

Claude Code asks for your permission the first time each AgentLaunch tool runs. The write tools
(approve, reject, edit, create) change your data, so read what they will do before allowing them.

## Tools

The 33 tools cover:

- AI answers: visibility per engine, competitors named, wrong facts, buyer questions, citations
- Keywords and competitors: keyword list, topic map, competitor keyword and backlink gaps
- Rankings: Google positions with weekly history, Google Search Console data
- Articles: list, read, plan, edit, approve, reject, retry, mark published
- Refreshing pages: suggestions for existing pages, rewrites to approve or discard
- Settings and health: approval mode, autopilot, articles per month, site audit, change log,
  background tasks

The full tool reference, setup guide, privacy policy and terms are linked from this plugin's
listing and from the AgentLaunch website. Questions go to the support address on the listing.

## Example prompts

- "Which competitors does Perplexity name instead of us, and for which questions?"
- "Which tracked keywords dropped on Google since last week?"
- "Plan an article on choosing a changelog tool for startups, but don't start writing yet."
- "What did AgentLaunch change on the site this month, and did clicks go up afterwards?"

## License

MIT for the files in this repository. The AgentLaunch service has its own terms.
