---
name: fix-wrong-facts
description: Find what AI assistants get wrong about your product and plan the fixes
argument-hint: "[site name or domain]"
when_to_use: Use when the owner asks what ChatGPT, Claude, Gemini, Perplexity or Grok get wrong about their product, or how to correct AI answers.
allowed-tools:
  - mcp__plugin_agentlaunch_agentlaunch__growth_list_sites
  - mcp__plugin_agentlaunch_agentlaunch__growth_ai_visibility
  - mcp__plugin_agentlaunch_agentlaunch__growth_settings
  - mcp__plugin_agentlaunch_agentlaunch__growth_citations
  - mcp__plugin_agentlaunch_agentlaunch__growth_articles
  - mcp__plugin_agentlaunch_agentlaunch__growth_get_article
---

# Fix wrong facts in AI answers

Find the facts AI assistants get wrong about the owner's product, show where each one comes from,
and propose fixes. Nothing is changed without the owner's yes.

Site asked for: $ARGUMENTS

## Steps

1. Call `growth_list_sites` and pick the site (match the name or domain above; if there are
   several and none was given, ask which one and stop).
2. Call `growth_ai_visibility` with `detail: "full"` and read the wrong-fact flags, the answers
   they came from, the engine and the question asked.
3. Call `growth_settings` to read the brand profile. Treat it as the source of truth for what the
   product does, who it is for and its pricing model. If the brand profile doesn't cover a fact,
   ask the owner rather than guess.
4. Call `growth_citations` to see which sites and pages the engines cite for those questions.
5. Call `growth_articles` (published and in review) so you know which existing articles could
   carry the correct fact.

## Report

For each wrong fact, one short block:

- **What the AI said** (engine, question, the quoted claim)
- **What is true** (from the brand profile, or "needs the owner to confirm")
- **Likely source** (a cited page, an outdated article of ours, or unknown)
- **Fix**: one of
  - edit one of our unpublished articles so it states the fact plainly (name the article),
  - plan a new article for the question with `growth_create_article`,
  - ask the cited site to correct their page (give the URL and contact if `growth_citations` has
    one),
  - update the brand profile in the dashboard if the profile itself is wrong.

Group repeated claims together. If there are no wrong facts, say so and show the share of voice
instead.

## Then ask

End with a numbered list of the fixes and ask the owner which ones to do. Only after they answer:

- create articles with `growth_create_article` (tell them it counts against the plan's articles
  once written),
- edit unpublished articles with `growth_update_article`, showing the changed paragraph first,
- after changes go live, offer to run `growth_check_ai_visibility` so the engines are asked again.

Never approve or publish anything from this command.
