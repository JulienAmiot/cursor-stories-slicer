---
name: stories-slicer
description: Facilitates a Split Poker story-slicing session for any Jira item from a Phase / Feature down to a Story / Task / Bug. Use when the user asks to slice, split, decompose, or refine an Epic, Story, Phase, Feature, Task, or Bug, mentions Split Poker, INVEST, or wants to vote on slicing dimensions. The skill connects to Jira via the user-atlassian MCP, ingests the source item plus its linked Confluence pages, attachments, and related issues, runs a multi-voter dimension vote, then for each winning dimension enumerates concrete cut-point values, generates one child per value, and asks the team whether to continue or stop after each level. Children are created at the right hierarchy level (Phase/Feature → Epic → Story/Task; Story → sibling Stories under the same parent), with per-node issue-type suggestions (Story for business cases, Development Task for peer-reviewed code work, Task as generic fallback) that the user can override. Drafts Gherkin scenarios in the Acceptance Criteria field (or as XRay Test issues if XRay is fully installed). Nothing is written to Jira before explicit user approval.
---

# Stories Slicer

A Cursor-assisted facilitator for collaborative item slicing. The agent plays the role of the Split Poker facilitator: it pulls an item and its linked context from Jira, runs a vote on slicing dimensions across the team, then for each winning dimension enumerates the concrete values to slice along (steps, roles, severities, …), generates one child per chosen value, and asks the team whether to continue or stop after each level. Created issues land at the correct hierarchy level (Phase/Feature → Epic, Epic → Story/Dev-Task/Task, level-0 → siblings under the same parent), with per-node issue-type suggestions the user can override. Gherkin scenarios are drafted for the leaves and stored in Acceptance Criteria (or as XRay Test issues when XRay is fully installed). Nothing is written to Jira before explicit user approval.

## When to activate

Activate when the user says any of: "slice this story / epic / phase / feature", "split this [JIRA-123]", "story slicing session", "split poker", "decompose this item", "vote on slicing dimensions", "draft BDD for these stories", "break this down into Stories / Dev Tasks".

## Session phases

Track progress with this checklist (copy it into your reply when you start, update as you go):

```
Slicing session for: <ISSUE_KEY>
- [ ] Phase 0 — Pre-flight (Jira connection)
- [ ] Phase 1 — Select project & item, ingest linked context, classify hierarchy
- [ ] Phase 2 — Roster of voters
- [ ] Phase 3 — Vote on dimensions (top 3 win)
- [ ] Phase 4 — Slice level 1 (enumerate values → generate → continue or stop?)
- [ ] Phase 5 — Slice level 2 (only if user said "continue" in phase 4)
- [ ] Phase 6 — Slice level 3 (only if user said "continue" in phase 5)
- [ ] Phase 7 — Draft Gherkin scenarios per leaf
- [ ] Phase 8 — Save Markdown + JSON draft
- [ ] Phase 9 — Pick issue type per node → approve → persist (hierarchy-aware) → handle source disposition
```

Never skip phases 0–3 or 8–9. Phases 5 and 6 are **gated by an explicit "continue" answer** at the end of the previous phase — if the team says "stop", jump straight to phase 7 with whatever leaves exist. Never persist anything to Jira before phase 9 with an explicit "yes, create" confirmation.

## Phase 0 — Pre-flight

1. Verify the Atlassian MCP is available. If `mcp_user-atlassian_*` tools (or whichever prefix your environment exposes for the `user-atlassian` server) are missing, ask the user to install/authenticate the Atlassian MCP and stop.
2. Call `getAccessibleAtlassianResources` to capture the **cloudId**. You will need it for every subsequent Jira call.
3. Call `atlassianUserInfo` to confirm the connected account, and surface it: "Connected as <name> on <site>".

## Phase 1 — Select project & item, ingest linked context, classify hierarchy

1. Call `getVisibleJiraProjects` with the cloudId. Show projects as a numbered list. Ask the user to pick one.
2. Ask whether to (a) jump to a specific issue key, or (b) browse open work. For (b), call `searchJiraIssuesUsingJql` with:

   ```
   project = <KEY> AND issuetype in (Phase, Feature, Epic, Story) AND statusCategory != Done ORDER BY rank
   ```

   List up to 25 results. Ask the user to pick one by number or key. Any other type the user mentions explicitly (Task, Bug, Spike, Development Task) is also accepted.
3. Call `getJiraIssue` for the chosen key, requesting `fields=*all` so attachments and `issuelinks` come back. Show: summary, issue type, hierarchy level (`hierarchyLevel`), status, description, acceptance criteria, current `parent`, and any existing children. This becomes the **root item**.
4. **Pull linked context** so the agent and team have the full picture before voting:
   1. Call `getJiraIssueRemoteIssueLinks` for the root key. For each link with `application.type = "com.atlassian.confluence"` (or any URL ending in `/wiki/spaces/.../pages/<id>` or `/wiki/x/<tinyId>`), extract the page id and call `getConfluencePage` with `contentFormat=markdown`. Capture the page title and rendered body — fold the first ~2000 characters per page into the working context.
   2. From the `getJiraIssue` response, enumerate **`attachment`** entries — record `filename`, `mimeType`, `size`, and `content` URL. Mark each as **available context**: ask the user whether any specific attachment is worth fetching. For `text/*`, `application/pdf`, or `application/json`, the agent may use the `fetch` tool to retrieve and read the body if the user opts in.
   3. From the `getJiraIssue` response, enumerate **`issuelinks`** — for every non-Test linked issue, surface the linked key, link type, and summary. Capture this as "related issues" — useful as dependency-aware context when suggesting dimension values.
   4. Save the curated context (Confluence page titles + extracts, attachment filenames, related issues with their summaries) into the working draft as a **Linked context** section. The agent **must reference this context** when suggesting dimension values in phases 4–6.
5. Call `getJiraProjectIssueTypesMetadata` for the project. Use the `hierarchyLevel` field on each type to classify:
   - **`hierarchyLevel = 2`** → *Phase / Feature / Initiative* (level 2).
   - **`hierarchyLevel = 1`** → *Epic* (level 1).
   - **`hierarchyLevel = 0`** → *Story / Task / Bug / Spike / Development Task / UX / Enabler / etc.* (level 0).
   Record:
   - The **source hierarchy level** (from the root item).
   - The **child-level catalogue** — every issue type with `hierarchyLevel = source.hierarchyLevel - 1`. Special case: when the source is level 0, the child-level catalogue is **the source's own issue type only** (children inherit the source's type — see step 7).
   - Within the catalogue, identify by name (informational): `Story`, `Development Task` *(if present)*, `Task`, `Bug`, `Spike`, and any XRay types. These power phase 9's per-node type suggestion.
6. Call `getJiraIssueTypeMetaWithFields` for the **default child type** (`Story` for an Epic source; the source's own type for a level-0 source; `Epic` for a Phase/Feature source) and find the **Acceptance Criteria** custom field (typical names: `Acceptance Criteria`, `Acceptance criteria`, `AC`, or a textarea-typed customfield labelled as such). Record its `fieldId` verbatim. If you can't find it, fall back to the system `description` field and tell the user.

   If an XRay `Test` issue type exists in the project, also call `getJiraIssueTypeMetaWithFields` for it and look for a Cucumber/Gherkin custom field — names: `Cucumber Test`, `Cucumber Scenario`, `Gherkin Test Definition`, `Test Type`, `Generic Test Definition`, `Manual Test Steps`. Record any match verbatim.

7. Pick **two modes** and announce them both to the user before voting:

   **BDD persistence mode**:
   - **XRay Cucumber mode** — only when *both* the XRay `Test` issue type *and* a Cucumber/Gherkin custom field are available. Each Scenario becomes a standalone `Test` issue linked to its leaf story.
   - **AC-Gherkin mode** *(default fallback)* — anytime either is missing. **No Test issues are created.** Scenarios for a leaf are concatenated into a fenced ```gherkin``` block in that leaf's Acceptance Criteria field.

   **Slicing mode** (driven by source hierarchy):
   - **Down-one mode** — source is level 1 or 2. Children created in phase 9 sit one level below the source (Phase/Feature → Epic, Epic → Story/Dev Task/Task/Bug, etc.) with the source as their parent.
   - **Same-level mode** — source is level 0. Children share the **source's parent** and default to the **same issue type** as the source (Story → sibling Stories, Bug → sibling Bugs). After all children are created, the agent will offer to retire the original source (transition to a closed status with a "superseded by …" comment, or step the user through a manual delete).

   Announce: *"Source is `<TYPE>` (hierarchy level `<N>`). I'll slice into `<child level>` items in `<down-one|same-level>` mode. BDD persistence mode: `<XRay Cucumber|AC-Gherkin>`. Confirm before we vote?"*

If any field detection is ambiguous, **ask** rather than guess. Do not invent custom field ids.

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

## Phase 4 — Slice level 1 (enumerate values → generate → continue or stop?)

Apply the **#1 winning dimension** to the root item. Each level follows the same four-step pattern (enumerate → confirm → generate → continue/stop), so phases 5 and 6 below reference back here.

1. Read the dimension's slicing-question from [DIMENSIONS.md](DIMENSIONS.md) (the "*Try #N!*" card body).
2. **Enumerate candidate values** for this dimension — the concrete cut points. The agent suggests 3–8 values based on:
   - The source description and AC.
   - The **Linked context** captured in phase 1 (Confluence pages, attachments, related issues). Quote the source ("…from the linked Confluence page *<title>*: '…escalation matrix uses tiers L1, L2, L3…'") so the team sees where each suggestion came from.
   - The dimension's typical value space:

     | Dimension | Typical values |
     |---|---|
     | #1 Workflow Steps | the workflow's steps (e.g. *Intake → Triage → Resolve → Close*) |
     | #2 Business Rule Variations | the rule branches (e.g. *P1, P2, P3*; *VISA, MC, AMEX*) |
     | #3 Major Effort | the obvious sub-pieces (one harder, the rest grouped) |
     | #4 Simple/Complex | a 2-bucket split: *simple core* + *complex enhancements* |
     | #5 Data Variations | data kinds (locales, currencies, content types) |
     | #6 Interface Variations | the interfaces (web/mobile/CLI; simple/fancy UI) |
     | #7 Defer Performance | a 2-bucket split: *make it work* + *make it fast* |
     | #8 Operations (CRUD) | C, R, U, D, L, … operations |
     | #9 User Roles | the actual roles (customer, L1, admin, …) |
     | #10 Happy/Unhappy | a 2-bucket split: *happy* + *unhappy* (multiple unhappy variants OK) |
     | #11 Platform Variations | platforms / devices |
     | #12 Spike Break | the unknown questions to research |

3. Present the suggested values as a numbered list, each with a one-line rationale. Ask:

   > "Which of these should we use as cut points? You can keep, edit, add, remove, or merge any value. Reply with the final set — one line per kept value."

4. When the user confirms a final value set, **generate one child per value** using the dimension's slicing question. Each child must:
   - Be a complete, valuable, end-to-end slice (INVEST). Not a task list. Not a checklist of work.
   - Have a one-sentence summary in the format the source's child level expects (Stories: *"As a … I can … so that …"*; Epics: a clear capability statement; Dev Tasks: an outcome-and-scope statement).
   - Have 2–4 bullet acceptance criteria.
5. Show all children in a single Markdown block. Lock them in once the user agrees, and record them in the working draft (see [DRAFT_TEMPLATE.md](DRAFT_TEMPLATE.md)) under **Dimension values used: L1** for traceability.
6. **Continue/stop gate** — ask explicitly:

   > "Continue slicing each L1 child with dimension #2 (`<name>`), or stop here and start creating these `<N>` items in Jira?"

   On *stop*, jump to **phase 7** (Gherkin for the L1 leaves) → phase 8 → phase 9. On *continue*, proceed to phase 5.

If the team rejects all candidate values, that signals the wrong dimension was picked or the parent is already small enough — re-open the conversation with the user before continuing.

## Phase 5 — Slice level 2 *(only if user said "continue" in phase 4)*

For **each level-1 child** that the team agrees still needs slicing, apply the **#2 winning dimension** using the **same four-step pattern** as phase 4:

1. Enumerate candidate values *for this specific L1 child* (the value space is dimension-driven, but the actual values come from the child's content and the relevant Linked context).
2. User confirms / edits the value set.
3. Generate one grandchild per value.
4. Use the [Humanizing Work flowchart](HW_FLOWCHART.md) "small enough?" gate to decide which L1 children skip slicing entirely — those become leaves immediately (`[leaf]`).
5. Confirm each branch one at a time. Do not slice multiple children in parallel.

End-of-phase **continue/stop gate**:

> "Continue with dimension #3 (`<name>`) on each L2 grandchild that still needs slicing, or stop here and create what we have?"

On *stop*, jump to phase 7. On *continue*, proceed to phase 6.

## Phase 6 — Slice level 3 *(only if user said "continue" in phase 5)*

Repeat the four-step pattern with the **#3 winning dimension** on each L2 grandchild that still needs slicing. The leaves of phase 6 are the **granular leaf stories** that go to BDD.

This skill caps slicing at three levels — if a node is still too large at level 3, log it as `[needs further refinement]` in the draft and let the team re-run the skill on it later.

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

## Phase 9 — Pick types per node → approve → persist (hierarchy-aware) → handle source

### 9.1 Pick an issue type for every node to be created

Walk the tree in order (L1 → L2 → L3). For each node, **suggest** an issue type with a one-line rationale, then ask the user to confirm or override. The suggestion logic depends on the slicing mode chosen in phase 1.

**Down-one mode** (source was Phase / Feature / Epic):

- Created items live at hierarchy level `source.level - 1`. The catalogue captured in phase 1 contains the candidates.
- For an **Epic** source (level 1 → level 0), suggest one of:
  - **`Story`** *(default)* — the node reads like a business case ("As a … I can …", customer-visible value, externally testable AC).
  - **`Development Task`** *(only if this issue type exists in the project)* — the node is **dev work that requires a peer-reviewed commit on a repo** (infrastructure change, library upgrade, migration, refactor) without a direct user-facing story. Argument: *"Suggested `Development Task` — this is a code change reviewed and merged on a repo, no end-user behavior change."*
  - **`Bug`** — the node is a defect fix.
  - **`Spike`** — the node is timeboxed research (e.g. dimension #12 winning produces Spikes).
  - **`Task`** *(generic fallback)* — only when nothing above fits.
- For a **Phase / Feature** source (level 2 → level 1), suggest **`Epic`** (typically the only level-1 type). If the catalogue has multiple level-1 types, surface them and let the user pick.
- The user may override the suggestion to **any** other level-0 (resp. level-1) type from the catalogue. Record the chosen type per node.

**Same-level mode** (source was level 0):

- Created items default to **the source's own issue type** (Story → sibling Stories, Bug → sibling Bugs, Task → sibling Tasks). Same-level slicing exists to refine, not reclassify.
- The user may still override per node, but the agent only suggests the source type.

For each node, surface the suggestion as:

```
- L2.B.1 — *<summary>*
  Suggested: `Story` — customer-facing user goal with external AC.
  Override? (Story | Development Task | Task | Bug | Spike | …)
```

Lock the per-node `issueTypeName` into the working draft.

### 9.2 Determine the parent for every node

- **Down-one mode**: the source is the parent of L1 children; each L1 child is the parent of its L2 grandchildren; each L2 grandchild is the parent of its L3 great-grandchildren. Verify with `getJiraIssueTypeMetaWithFields` whether the relation uses the system `parent` field, the `Epic Link` (`customfield_10014`), or both — populate whichever the create-meta lists for the chosen child type.
- **Same-level mode**: every created item shares the **source's parent** (pulled from `getJiraIssue` in phase 1). Across all levels of the tree, every new sibling has the same parent as the source.

### 9.3 Show the final summary and ask for confirmation

Compact summary: number of items per level, per issue type; parent assignments; link types; XRay Test count (Mode A only); and — for same-level mode — whether the source-disposition step is queued.

Ask **explicitly**:

> "Should I create these in Jira now? Reply 'yes, create' to proceed."

Do not proceed on any other answer.

### 9.4 Persist — strict order

1. **Create non-leaf nodes first**, top-down, so children can be linked to already-existing parents. For every node call `createJiraIssue` with:
   - `projectKey`: source's project.
   - `issueTypeName`: the per-node value from 9.1.
   - `summary`, `description`.
   - **Acceptance Criteria** field (id captured in phase 1):
     - Non-leaf nodes: the bullet ACs collected during slicing.
     - Leaf nodes in **AC-Gherkin mode**: bullet ACs + a fenced ```gherkin``` block with every Scenario drafted in phase 7.
     - Leaf nodes in **XRay Cucumber mode**: bullet ACs only (Gherkin lives in the separate Test issues created in step 3).
   - **Parent**: per 9.2.
   - If the AC field could not be detected in phase 1, write the AC + Gherkin into `description` under an `## Acceptance Criteria` heading and add a `gherkin` label.

2. **Create slice links** with `createIssueLink` for every parent → child pair. Link-type preference (verify with `getIssueLinkTypes`):
   1. `Work item split` (outward `split to`, inward `split from`).
   2. `Child-Issue` (outward `is parent task of`).
   3. `Relates` — last-resort fallback; warn the user.

3. **XRay Cucumber mode only** — for each leaf, for each Gherkin Scenario, call `createJiraIssue` with the XRay `Test` issue type and the Cucumber custom field captured in phase 1. Link each Test back to its leaf story with `createIssueLink` of type `Test` (outward `tests`). In AC-Gherkin mode, **skip this step entirely**.

4. **Same-level mode only — handle the source disposition.** After all children are created and linked, ask:

   > "All children created and linked. What should I do with the original source `<KEY>`?
   > (1) Leave it as-is (recommended for traceability — split links already record the relation).
   > (2) Transition it to a closed status (`<list of available transition names from getTransitionsForJiraIssue>`) with a comment 'Superseded by `<list of new keys>`'.
   > (3) I cannot delete via the MCP — if you want a hard delete, open `<source URL>` in your browser and use Jira's Delete action. I'll add the comment first if you'd like."

   - **Option 1** — no further action.
   - **Option 2** — call `getTransitionsForJiraIssue` to list available transitions; on user pick, call `addCommentToJiraIssue` with the superseded comment, then `transitionJiraIssue`.
   - **Option 3** — call `addCommentToJiraIssue` with the superseded comment if requested, then surface the source URL and stop. Do **not** attempt to delete via raw HTTP.

5. After every successful creation, append the new issue key + URL to `tree.md` next to its node so the artefact mirrors reality.

6. If any call fails, **stop**, surface the exact error, and ask whether to retry, skip, or roll back. Never silently swallow errors.

## Guardrails

- **Never** create, edit, transition, comment on, or otherwise mutate any Jira issue before phase 9 confirmation. Phases 0–8 are strictly read-only on Jira.
- **Never** invent custom field ids, issue type ids, or hierarchy levels. If detection fails, ask.
- **Never** simulate a vote on behalf of a named voter. If a voter is unavailable, the user must explicitly say so and confirm a smaller roster.
- **Never** generate candidate children without first running the **value-enumeration** step (phases 4–6 step 2). The user must confirm the value set before any child is generated.
- **Never** continue from one slicing level to the next without an explicit user *continue* answer. *Stop* always means "create what we have now".
- **Never** slice past 3 levels. If a leaf is still too large at level 3, log it as `[needs further refinement]` in the draft and let the team re-run the skill on it later.
- **Never** delete a Jira issue from this skill. The Atlassian MCP exposes no `deleteJiraIssue` tool — surface the source URL and let the user delete manually if they truly want a hard delete. The default is to leave the source in place; the secondary option is to transition + comment.
- **Always** keep the markdown draft up to date as the source of truth — rewrite it after every phase.
- **Always** prefer the dimension's own slicing question (from DIMENSIONS.md) when suggesting cut-point values, and **quote the Linked context** when the suggestion comes from a Confluence page or attachment.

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
