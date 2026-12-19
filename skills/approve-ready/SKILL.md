---
name: approve-ready
description: Review AgentLaunch drafts waiting for approval and approve or reject them with your OK
argument-hint: "[site name or domain]"
disable-model-invocation: true
allowed-tools:
  - mcp__plugin_agentlaunch_agentlaunch__growth_list_sites
  - mcp__plugin_agentlaunch_agentlaunch__growth_settings
  - mcp__plugin_agentlaunch_agentlaunch__growth_articles
  - mcp__plugin_agentlaunch_agentlaunch__growth_get_article
  - mcp__plugin_agentlaunch_agentlaunch__growth_refresh_items
---

# Approve ready articles

Walk the owner through the drafts waiting for approval on one AgentLaunch site. Approving can
publish to the live site, so every approval needs the owner's explicit yes.

Site asked for: $ARGUMENTS

## Steps

1. Call `growth_list_sites` and pick the site (match the name or domain above; if there are
   several and none was given, ask which one and stop).
2. Call `growth_settings` to learn the approval mode and the publish target, so you can say what
   approving will do (publish straight away, open a pull request on GitHub, or wait for the owner
   to copy the Markdown).
3. Call `growth_articles` with `status: "review"`. If there are none, say so and also check
   `growth_refresh_items` for rewrites waiting under revisions; offer those instead.
4. For each draft, call `growth_get_article` (Markdown is enough) and read its quality checks.

## Show the drafts

A numbered list, one block per draft:

- title, target keyword, word count
- two lines on what it says
- quality checks that failed or warned, if any
- anything that looks wrong: claims about the product that contradict the brand profile, broken
  or missing links, a title over 60 characters, a meta description over 160

Then recommend one of approve, edit first, or reject for each, with a one-line reason.

## Act only on the owner's answer

Ask: "Which ones should I approve, edit or reject?" Wait for the answer. Then:

- **approve**: `growth_approve_article`. Pass `publish_now: true` only if the owner asked to
  publish now.
- **edit**: show the exact change, get a yes, then `growth_update_article` with only the changed
  fields. Offer to approve after.
- **reject**: `growth_reject_article`. Warn first that its keyword will be skipped.

For a rewrite under revisions, use `growth_approve_revision` or `growth_discard_revision` the same
way.

Never approve, reject or edit a draft the owner didn't name. After acting, list what was done and
any errors (a 402 means a plan limit; a 409 usually means the article changed status meanwhile).
If the site publishes by hand (Markdown export), remind the owner to run `growth_mark_published`
with the live URL once it is up.
