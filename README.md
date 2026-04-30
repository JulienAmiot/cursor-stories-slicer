# stories-slicer (Cursor skill)

A **Cursor Agent Skill** that turns the chat into a Split Poker facilitator. It pulls any Jira item (Phase, Feature, Epic, Story, Task, Bug, …) plus its linked Confluence pages and attachments, runs a multi-voter dimension vote, then runs up to **`MAX_DIMENSIONS`** rounds (default 3) — round R asks the team for the **values** of the R-th-place dimension, with a continue/stop gate after each round. The final stories are the **Cartesian product** of the chosen value sets — e.g. roles `{a, b, c}` × steps `{d, e}` × rules `{f, g, h, i}` = 24 leaves named `9a1d2f`, `9a1d2g`, …, `9c1e2i`. Each leaf gets a coherent summary, a functional scenario (Gherkin), and an issue-type suggestion before anything is created. Persistence is hierarchy-aware: Phase/Feature → Epic, Epic → Story / Dev Task / Task / Bug, level-0 → siblings of the source under the same parent. Gherkin lands as XRay Test issues if XRay is fully installed, otherwise inside the leaf's Acceptance Criteria field. Nothing hits Jira until you say "yes, create".

## Activate it

In any Cursor session in this repo, just say:

> "Let's slice HOV-3670 with the team — Alice, Bob, Carol, Dan."

…or *"split poker on this epic"*, *"decompose this feature into Epics"*, *"break this Story into siblings under the same parent"*, etc. The agent reads `SKILL.md` and starts the session.

## What's in this folder

| File | Purpose |
|---|---|
| `SKILL.md` | The 9-phase workflow followed by the agent. The entry point. |
| `DIMENSIONS.md` | 16 dimension cards (vote face + slicing question) — 12 from Olivier Le Lan's Split Poker deck plus four local extensions: #13 Region/Country, #14 Language, #15 Data Source (data-platform ingest), #16 Activation Target (data-platform publish). |
| `HW_FLOWCHART.md` | Richard Lawrence's *Humanizing Work* flowchart — used as the "is it small enough?" gate and as a fallback dimension catalogue. |
| `BDD_TEMPLATES.md` | Gherkin format, XRay Test-issue creation template, and AC-Gherkin payload examples. |
| `DRAFT_TEMPLATE.md` | Markdown template the agent fills in `slicing-sessions/<DATE>-<KEY>/tree.md` — flat leaves table + per-round value sets. |

## Prerequisites

- The **`user-atlassian` MCP** must be configured and authenticated. The agent uses it for every Jira call.
- Your Jira project has the **XRay** plugin if you want auto-created Test issues. Without XRay, the skill falls back to plain Gherkin in story descriptions (the agent will warn you).
- A team to vote — the skill explicitly does **not** auto-cast votes on anyone's behalf.

## What the skill creates (and where)

- **In your repo**: `slicing-sessions/<YYYY-MM-DD>-<ISSUE_KEY>/tree.md` and `tree.json` — the audit trail (linked context, vote tally, per-round value sets, **leaves table**, persistence plan, source disposition, persistence log). The model is **flat** (source + N leaves) — no intermediate parents.
- **In Jira (only after you confirm)**:
  - One issue per leaf at the right hierarchy level — type per leaf is suggested by the agent (Story / Development Task / Task / Bug / Spike / …) and confirmable by you.
  - Slice links from source (or source's parent in same-level mode) to each leaf (`Work item split` → `Child-Issue` → `Relates`).
  - In XRay Cucumber mode only: one Test issue per Gherkin Scenario linked with `Test`.
  - In same-level mode (level-0 source): siblings under the source's parent, then optionally a transition + comment on the original ("Superseded by …"). The skill never deletes a Jira issue — that's a manual step the user controls.

Nothing is written to Jira before phase 9 and an explicit "yes, create" from you.

## Reference sources

The original cards and flowchart are **not** redistributed in this repo (copyright belongs to the original authors). When you want the visuals during a session, open the upstream pages directly:

- **Split Poker** — Olivier Le Lan: <https://www.neosoft.fr/nos-publications/blog-tech/split-poker/>
- **Humanizing Work — Story Splitting Flowchart** — Richard Lawrence: <https://www.humanizingwork.com/the-humanizing-work-guide-to-splitting-user-stories/>

The textual content the skill actually uses lives in `DIMENSIONS.md` (vote face + slicing question per card) and `HW_FLOWCHART.md` (flowchart-as-text + INVEST recap). The agent quotes the URLs above at session start (see *Credits* in `SKILL.md`).

## Tweaking the skill

- **Change the dimension catalogue**: edit `DIMENSIONS.md`. Add/remove cards. The vote tally adapts automatically.
- **Tighten the BDD style**: edit `BDD_TEMPLATES.md`. The agent reads it during phase 7.
- **Change the link types or persistence order**: edit phases 8–9 of `SKILL.md`.
- **Cap slicing depth**: edit `MAX_DIMENSIONS` in the *Configuration* section of `SKILL.md` (default `3`, accepted `1..3`). Or override per-session by saying *"slice with up to 2 dimensions only"* at the start.
- **Change the warn-at-N threshold**: search for `N_leaves > 30` in `SKILL.md` and `BDD_TEMPLATES.md` if your team is fine with bigger Cartesian products.

## Credits

- **Split Poker** — Olivier Le Lan: <https://www.neosoft.fr/nos-publications/blog-tech/split-poker/>. Cards #1–#12 of the dimension deck come from this work.
- **How To Split A User Story** flowchart and *Humanizing Work Guide* — Richard Lawrence, *Humanizing Work* (© 2011–2020): <https://www.humanizingwork.com/the-humanizing-work-guide-to-splitting-user-stories/>.
- **Local extensions** — #13 Region/Country, #14 Language, #15 Data Source, #16 Activation Target. Authored in this repo to cover global / multi-locale and data-platform contexts the original Le Lan deck doesn't address head-on.
- The skill itself — facilitator workflow, Jira persistence, Cartesian-product slicing, BDD modes — lives in this repo.

All credit for the underlying methods goes to the original authors. The agent quotes them verbatim at the start of every session (see the *Credits* section in `SKILL.md`).
