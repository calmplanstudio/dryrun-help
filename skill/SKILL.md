---
name: dry-run-release-drill
description: After you ship a release to a service whose Jira site has the Dry Run app, start a safe practice incident (a drill) for that release through Atlassian's MCP server, follow it, and summarise the result. Use when the user asks to rehearse recovery for a release, or after a deploy when the user has asked you to drill releases.
license: MIT
---

# Rehearse the recovery for a release with Dry Run

Dry Run is a Forge app for Jira Service Management. It runs practice incidents (drills) inside Jira: a `[DRILL]` work item, labelled `dry-run-drill`, whose alerts and messages arrive on a clock while people respond in comments. Drills never page anyone, never create alerts and never contact customers.

Its tools reach you through Atlassian's MCP server, once a site admin has turned them on:

| Tool | Use it to | Inputs |
|---|---|---|
| `start-drill` | Start a drill built from the latest deploy | `scenario` (default `release-broke`), `level` (`easy`, `normal`, `hard`; default `normal`), `project` (optional Jira project key), `speed` (1 = real time, or 2, 5, 10) |
| `drill-status` | Check a running drill | `issueKey` (required) |
| `drill-report` | Read the scored report after the drill ends | `issueKey` (required) |
| `replay-incident` | Replay a resolved past incident instead | `incidentKey` (optional; leave it out and Dry Run picks the most replayable one), `project`, `speed` |

## When to use this skill
- The user asks you to rehearse, drill or practise recovery for a release you shipped.
- The user asked earlier for a drill after each release, and you've just shipped one.

Don't use it when someone describes a real, live outage. Drills are practice only: point them to their real incident process instead.

## Steps
1. **Confirm first.** In one line, tell the user what you're about to start and that nobody is paged, for example: "I'll start a Dry Run release drill (Today's release broke, normal level, real time) in Jira. Nobody is paged and customers can't see it. Go ahead?" Wait for a yes.
2. **Start it.** Call `start-drill` with `scenario: "release-broke"` and `level: "normal"`. Only pass `speed` if the user asks for demo speed, and only pass `project` if they name one. The answer starts with a link to the drill work item and its key (for example `FERN-40`). Keep the key.
3. **Hand it to the people.** A drill tests how people respond, so don't answer the drill's messages yourself. Share the link and say: "Open the work item and click Drill control room. Respond in comments as you would for real."
4. **Follow it, if asked.** Call `drill-status` with the key when the user asks how it's going, or at most every few minutes if they asked you to watch it. Repeat only what it returns: it is spoiler-safe on purpose, so don't guess what happened last time or what the planted clues are.
5. **Summarise when it ends.** Ending a drill is a person's decision in the control room (you can't end it through MCP). Once `drill-status` says the drill has ended, call `drill-report` and summarise it in a few lines:
   - the overall score;
   - which targets were met, and which were late or missed;
   - the gaps, each with its Jira follow-up key;
   - the debrief link.

## If something fails
- **The tools aren't listed:** they're off by default. A site or org admin turns them on in admin.atlassian.com > Apps > Sites > the site > Connected apps > Dry Run.
- **"App ... is not allowed to expose its tools over the external MCP endpoint on this site":** a known Atlassian issue for apps installed on both Jira and Confluence. Ask the admin to turn Dry Run's tools off and on again. If it still fails, disconnect Confluence from Dry Run, turn the tools on, then reconnect Confluence.
- **"You don't have access to that project":** the user needs permission to browse the project, create work items and comment in it. Ask them to pick another project or ask a Jira admin.
- **No deploy data:** the drill falls back to the demo company or to manual context, and the drill's briefing says so. Tell the user.
