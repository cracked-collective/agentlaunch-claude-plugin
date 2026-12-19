---
name: weekly-review
description: This week's AI answers, Google rankings and articles waiting for approval, for one AgentLaunch site
argument-hint: "[site name or domain]"
when_to_use: Use when the owner asks how their AgentLaunch site did this week, for a weekly SEO or AI visibility summary, or what is waiting for their approval.
allowed-tools:
  - mcp__plugin_agentlaunch_agentlaunch__growth_list_sites
  - mcp__plugin_agentlaunch_agentlaunch__growth_overview
  - mcp__plugin_agentlaunch_agentlaunch__growth_ai_visibility
  - mcp__plugin_agentlaunch_agentlaunch__growth_rank_history
  - mcp__plugin_agentlaunch_agentlaunch__growth_articles
  - mcp__plugin_agentlaunch_agentlaunch__growth_search_console
  - mcp__plugin_agentlaunch_agentlaunch__growth_tasks
---

# AgentLaunch weekly review

Give the owner a short weekly review of one AgentLaunch site. Only read data in this command. Do
not approve, reject, publish or change anything.

Site asked for: $ARGUMENTS

## Steps

1. Call `growth_list_sites`. If a site name or domain was given above, pick the site that matches
   it. If none was given and there is one site, use it. If there are several, list them and ask
   which one, then stop.
2. Call these for the site (they are independent, so call them together):
   - `growth_overview` for the plan, usage and what needs attention
   - `growth_ai_visibility` with `detail: "summary"` for AI answers
   - `growth_rank_history` for Google positions
   - `growth_articles` with `status: "review"` for drafts waiting for approval
   - `growth_search_console` with `limit: 10`, if Search Console is connected (skip quietly if it
     says it isn't)
3. If the overview or the AI answers mention failed work, call `growth_tasks` and include what
   failed.

## Write the review

Keep it under 300 words, in this order, with plain headings:

- **AI answers**: share of voice and score with the change, each engine in one line (mentioned
  and cited counts), the competitors named most, and how many wrong facts were found. Quote at most
  two answers that miss the product.
- **Google**: tracked keywords that moved up or down the most (position and change), and any new
  page-one rankings. Add Search Console clicks and impressions for the last 28 days if available.
- **Waiting for you**: each draft in review with its title, keyword and one line on what it
  covers. Say how many there are in total.
- **Needs attention**: anything the overview flags, failed tasks, or plan limits close to full.
- **Next steps**: up to three concrete actions, each pointing at the command or tool that does it
  (for example `/agentlaunch:approve-ready` for the drafts, `/agentlaunch:fix-wrong-facts` for
  wrong facts).

Use numbers from the tools only. If a tool returns nothing for a section, say so in one line
instead of guessing. If a tool returns a 402 error, the plan doesn't include that feature or
its allowance is used up; say that and move on.
