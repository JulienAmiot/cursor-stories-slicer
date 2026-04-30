---
name: stories-slicer
description: Facilitates a Split Poker story-slicing session for a Jira Epic or User Story. Use when the user asks to slice, split, decompose, or refine a story or epic, mentions Split Poker, INVEST, or wants to vote on slicing dimensions. The skill connects to Jira via the user-atlassian MCP, runs a multi-voter dimension vote, recursively slices the item across the top three dimensions, drafts BDD scenarios in Gherkin, and creates linked Jira issues plus XRay Test issues only after explicit user approval.
---

# Stories Slicer

A Cursor-assisted facilitator for collaborative user-story slicing. The agent plays the role of the facilitator in a Split Poker session: it pulls an item from Jira, runs a vote on slicing dimensions across the team, applies the top three dimensions recursively to produce a 3-level tree of granular stories, then drafts Gherkin scenarios as XRay Test issues — all reviewed before anything is written to Jira.

## When to activate

Activate when the user says any of: "slice this story", "split this epic", "story slicing session", "split poker", "let's split [JIRA-123]", "decompose [issue]", "vote on slicing dimensions", "draft BDD for these stories".

## Session phases

Track progress with this checklist (copy it into your reply when you start, update as you go):

```
Slicing session for: <ISSUE_KEY>
- [ ] Phase 0 — Pre-flight (Jira connection, XRay detection)
- [ ] Phase 1 — Select project & item
- [ ] Phase 2 — Roster of voters
- [ ] Phase 3 — Vote on dimensions (top 3 win)
- [ ] Phase 4 — Slice level 1 (top dimension)
- [ ] Phase 5 — Slice level 2 (2nd dimension, applied per child)
- [ ] Phase 6 — Slice level 3 (3rd dimension, applied per grandchild)
- [ ] Phase 7 — Draft Gherkin scenarios per leaf
- [ ] Phase 8 — Save Markdown + JSON draft
- [ ] Phase 9 — Approval & persist to Jira (only after explicit user OK)
```

Never skip phases. Never persist anything to Jira before phase 9 with an explicit "create the issues" confirmation.

## Phase 0 — Pre-flight

1. Verify the Atlassian MCP is available. If `mcp_user-atlassian_*` tools (or whichever prefix your environment exposes for the `user-atlassian` server) are missing, ask the user to install/authenticate the Atlassian MCP and stop.
2. Call `getAccessibleAtlassianResources` to capture the **cloudId**. You will need it for every subsequent Jira call.
3. Call `atlassianUserInfo` to confirm the connected account, and surface it: "Connected as <name> on <site>".

## Phase 1 — Select project & item

1. Call `getVisibleJiraProjects` with the cloudId. Show projects as a numbered list. Ask the user to pick one.
2. Ask whether to (a) jump to a specific issue key, or (b) browse open Epics/Stories. For (b), call `searchJiraIssuesUsingJql` with:

   ```
   project = <KEY> AND issuetype in (Epic, Story) AND statusCategory != Done ORDER BY rank
   ```

   List up to 25 results. Ask the user to pick one by number or key.
3. Call `getJiraIssue` for the chosen key. Show: summary, issue type, status, description, acceptance criteria, current parent / children. This becomes the **root item**.
4. Call `getJiraProjectIssueTypesMetadata` for the project. Identify:
   - The Story issue type id (used for child stories).
   - Any **XRay** issue types (look for names containing "Test", "Test Plan", "Test Set"). Capture the id of the XRay **Test** type. If absent, warn the user and offer to fall back to plain Gherkin attached to the leaf story description.
5. Call `getJiraIssueTypeMetaWithFields` for the XRay Test type to surface the Cucumber Gherkin custom field id (commonly `customfield_xxxxx` named "Cucumber Test", "Gherkin Test Definition", or similar). Record this field id verbatim — you will use it in `createJiraIssue` later.

If any field detection fails, **ask** rather than guess. Do not invent custom field ids.

## Phase 2 — Roster of voters

Ask: "Who is voting today? Give me the names, comma-separated."

- Record the list verbatim — names are how you address each voter.
- A vote with one voter is allowed but flag it: "Heads up, with a single voter this is just your own ranking."
- Re-confirm the list before opening the vote.

## Phase 3 — Vote on dimensions

Read [DIMENSIONS.md](DIMENSIONS.md) and present the 12 cards (compact form, one card per line: number + name + the trigger question). Then run the vote round:

> "Each of you, vote for the **one** dimension you think we should slice along first. I'll go through each of you in order — answer with the card number or name."

Loop **strictly one voter at a time**, calling them by name, waiting for their answer before moving on:

```
Alice — your vote? …
Bob — your vote? …
…
```

When a voter is unsure, point them to the card's question on DIMENSIONS.md and let them re-vote. Record each vote as `{voter, dimension_id, dimension_name}`.

Once all votes are in, tally and rank. The **top 3** dimensions win and become the slicing axes for phases 4, 5, 6 (in order). Tie-breaking:

1. If 3rd place is tied, ask the tied voters to re-vote between the tied options only (single-voter ranked tie-break).
2. If still tied, the user (as session lead) picks.

Print the final ranking before moving on:

```
Vote tally:
1. #6 Interface Variations (3 votes) — slice level 1
2. #2 Business Rule Variations (2 votes) — slice level 2
3. #1 Workflow Steps (2 votes) — slice level 3
4. #4 Simple/Complex (1 vote)
…
```

## Phase 4 — Slice level 1

Apply the **#1 winning dimension** to the root item.

1. Read the dimension's slicing-question from DIMENSIONS.md (the "*Try #N!*" card body).
2. Propose **2 to 5** candidate child stories. Each candidate must:
   - Be a complete, valuable, end-to-end slice (INVEST). Not a task. Not a sub-task list.
   - Have a one-sentence "As a … I can … so that …" summary.
   - Have 2–4 bullet acceptance criteria.
3. Show all candidates in a single Markdown block. Ask for refinements.
4. When the user (and team) confirms, lock the level-1 children. Record them in the working draft (see [DRAFT_TEMPLATE.md](DRAFT_TEMPLATE.md)).

If the team rejects all candidates, that is a signal the wrong dimension was picked or the parent is already small enough — re-open the conversation with the user before continuing.

## Phase 5 — Slice level 2

For **each level-1 child**, apply the **#2 winning dimension**:

- If the child is already INVEST-small (the team agrees), mark it as a leaf with `[leaf]` and skip slicing. Use the [Humanizing Work flowchart](HW_FLOWCHART.md) gate as the agreed test for "small enough".
- Otherwise, propose 2–4 grandchildren using the dimension's slicing question.
- Confirm each branch one at a time. Do not slice multiple children in parallel — it confuses the conversation.

## Phase 6 — Slice level 3

Repeat phase 5 with the **#3 winning dimension** on each grandchild. Leaves of phase 6 are the **granular leaf stories** that go to BDD.

Stop slicing as soon as a node is INVEST-small, even before reaching level 3. A 2-level tree with all leaves small is better than a 3-level tree forced for symmetry.

## Phase 7 — Draft Gherkin scenarios

For each leaf story, draft Gherkin scenarios. Read [BDD_TEMPLATES.md](BDD_TEMPLATES.md) for the exact format and XRay-Test issue templates.

Minimum per leaf:

- 1 happy-path Scenario.
- 1 unhappy / edge-case Scenario when the dimension or AC suggests one (e.g. *Happy/Unhappy* dimension, *Business Rule Variations*, validations, error cases).

Each scenario corresponds to one XRay Test issue.

## Phase 8 — Save the draft

Write two files to `slicing-sessions/<YYYY-MM-DD>-<ISSUE_KEY>/`:

1. `tree.md` — human-readable Markdown rendering using [DRAFT_TEMPLATE.md](DRAFT_TEMPLATE.md). Include:
   - Source issue (key, link, summary).
   - Voter roster.
   - Vote tally.
   - Full 3-level tree with leaf flags.
   - Per-leaf Gherkin scenarios.
2. `tree.json` — machine-readable structure with the same content. Schema:

   ```json
   {
     "source": { "key": "ABC-123", "summary": "...", "url": "..." },
     "voters": ["Alice", "Bob"],
     "tally": [{ "rank": 1, "dimension": 6, "name": "Interface Variations", "votes": 3 }],
     "tree": {
       "summary": "...", "ac": ["..."], "leaf": false,
       "dimensionApplied": 6,
       "children": [ /* recursive nodes */ ]
     }
   }
   ```

Both files are **drafts**. Nothing is in Jira yet.

## Phase 9 — Approval & persist to Jira

1. Show a compact summary: number of stories to create, number of XRay tests, parent links to be created.
2. Ask **explicitly**: "Should I create these in Jira now? Reply 'yes, create' to proceed." Do not proceed on any other answer.
3. On confirmation, in this strict order:
   1. For every non-leaf node (and every leaf story), call `createJiraIssue` with:
      - `projectKey`: same as root.
      - `issueTypeName`: `Story` (or the project's child-of-Epic story type).
      - `summary`, `description`, acceptance criteria block.
      - For root's direct children: set the parent / Epic Link to the root issue key.
   2. For every parent → child pair created, call `createIssueLink` with link type `is split by` (or the team's preferred type — confirm at runtime via `getIssueLinkTypes`). Fall back to `Relates`.
   3. For each leaf story, for each Gherkin scenario, call `createJiraIssue` with:
      - `issueTypeName`: the **XRay Test** type captured in phase 0.
      - The Cucumber/Gherkin custom field id captured in phase 0, populated with the scenario body.
      - Standard `Tests` link (or `createIssueLink` with `Tests`) to its parent leaf story.
4. After every successful creation, append the new issue key + URL to `tree.md` next to its node, so the artefact mirrors reality.
5. If any call fails, **stop**, surface the exact error, and ask whether to retry, skip, or roll back. Never silently swallow errors.

## Guardrails

- **Never** create or edit Jira issues before phase 9 confirmation.
- **Never** invent custom field ids. If detection fails, ask.
- **Never** simulate a vote on behalf of a named voter. If a voter is unavailable, the user must explicitly say so and confirm a smaller roster.
- **Never** slice past 3 levels. If a leaf is still too large at level 3, log it as `[needs further refinement]` and let the team re-run the skill on it later.
- **Always** keep the markdown draft up to date as the source of truth — rewrite it after every phase.
- **Always** prefer the dimension's own slicing question (from DIMENSIONS.md) when generating candidate children. The question shapes the answer.

## Reference assets

The original visual cards and flowchart live in the parent repo (relative to this skill folder, two levels up):

- `../../../split-poker-olivier-le-lan/examples/` — the 12 Split Poker cards as PNGs (questions and slicing prompts).
- `../../../humanizing-work-richard-lawrence/HW-Story-Splitting-Flowchart.pdf` — Richard Lawrence's flowchart.

Open them with the user when you want to share the visual during a session. The textual content is mirrored in [DIMENSIONS.md](DIMENSIONS.md) and [HW_FLOWCHART.md](HW_FLOWCHART.md) so the agent never has to re-OCR images.

## Files in this skill

- [SKILL.md](SKILL.md) — this file (workflow).
- [DIMENSIONS.md](DIMENSIONS.md) — the 12 Split Poker dimensions, voting card text + slicing question.
- [HW_FLOWCHART.md](HW_FLOWCHART.md) — the Humanizing Work decision tree, used as the "small enough?" gate and as a fallback dimension catalogue.
- [BDD_TEMPLATES.md](BDD_TEMPLATES.md) — Gherkin scenario format + XRay Test issue template (incl. how to fill the Cucumber custom field).
- [DRAFT_TEMPLATE.md](DRAFT_TEMPLATE.md) — the Markdown shape of `tree.md` written in phase 8.
