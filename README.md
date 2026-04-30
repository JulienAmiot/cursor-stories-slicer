# stories-slicer (Cursor skill)

A **Cursor Agent Skill** that turns the chat into a Split Poker facilitator: pull any Jira item (Phase, Feature, Epic, Story, Task, Bug, …) plus its linked Confluence pages and attachments, vote on slicing dimensions, then for each winning dimension enumerate the concrete cut-point values, generate one child per value, and ask the team after each level whether to continue or stop. Children land at the right Jira hierarchy level (Phase/Feature → Epic, Epic → Story / Dev Task / Task / Bug, level-0 → siblings under the same parent), with per-node issue-type suggestions you can override. Gherkin scenarios are drafted for the leaves and persisted in Acceptance Criteria — or as XRay Test issues when XRay is fully installed. Nothing hits Jira until you say "yes, create".

## Activate it

In any Cursor session in this repo, just say:

> "Let's slice HOV-3670 with the team — Alice, Bob, Carol, Dan."

…or *"split poker on this epic"*, *"decompose this feature into Epics"*, *"break this Story into siblings under the same parent"*, etc. The agent reads `SKILL.md` and starts the session.

## What's in this folder

| File | Purpose |
|---|---|
| `SKILL.md` | The 9-phase workflow followed by the agent. The entry point. |
| `DIMENSIONS.md` | The 12 Split Poker cards (vote face + slicing question). |
| `HW_FLOWCHART.md` | Richard Lawrence's *Humanizing Work* flowchart — used as the "is it small enough?" gate and as a fallback dimension catalogue. |
| `BDD_TEMPLATES.md` | Gherkin format and XRay Test-issue creation template. |
| `DRAFT_TEMPLATE.md` | Markdown template the agent fills in `slicing-sessions/<DATE>-<KEY>/tree.md`. |

## Prerequisites

- The **`user-atlassian` MCP** must be configured and authenticated. The agent uses it for every Jira call.
- Your Jira project has the **XRay** plugin if you want auto-created Test issues. Without XRay, the skill falls back to plain Gherkin in story descriptions (the agent will warn you).
- A team to vote — the skill explicitly does **not** auto-cast votes on anyone's behalf.

## What the skill creates (and where)

- **In your repo**: `slicing-sessions/<YYYY-MM-DD>-<ISSUE_KEY>/tree.md` and `tree.json` — the audit trail (linked context, vote tally, per-level value sets, full tree, persistence plan, source disposition, persistence log).
- **In Jira (only after you confirm)**:
  - Child issues at the right hierarchy level — type per node is suggested by the agent (Story / Development Task / Task / Bug / Spike / …) and confirmable by you.
  - Slice links between parent and child (`Work item split` → `Child-Issue` → `Relates`).
  - In XRay Cucumber mode only: one Test issue per Gherkin Scenario linked with `Test`.
  - In same-level mode (level-0 source): siblings under the source's parent, then optionally a transition + comment on the original ("Superseded by …"). The skill never deletes a Jira issue — that's a manual step the user controls.

Nothing is written to Jira before phase 9 and an explicit "yes, create" from you.

## Reference assets

The skill is designed to live next to its source material in this repo:

- `../../../split-poker-olivier-le-lan/examples/` — original Split Poker card images (Olivier Le Lan).
- `../../../humanizing-work-richard-lawrence/HW-Story-Splitting-Flowchart.pdf` — original flowchart (Richard Lawrence / Humanizing Work).

You can open these alongside the chat during a session to share visuals with the team.

## Tweaking the skill

- **Change the dimension catalogue**: edit `DIMENSIONS.md`. Add/remove cards. The vote tally adapts automatically.
- **Tighten the BDD style**: edit `BDD_TEMPLATES.md`. The agent reads it during phase 7.
- **Change the link types or persistence order**: edit phases 8–9 of `SKILL.md`.
- **Cap slicing depth**: change "3 levels" in `SKILL.md` if your team prefers 2 levels (or the reverse for very large epics).

## Credits

- *Split Poker* — Olivier Le Lan.
- *How To Split A User Story* flowchart — Richard Lawrence, Humanizing Work (© 2011-2020). See <http://www.richardlawrence.info/splitting-user-stories/>.
- The skill itself — facilitator workflow + XRay automation: this repo.
