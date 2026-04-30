---
name: stories-slicer
description: Facilitates a Split Poker slicing session for any Jira item (Phase, Feature, Epic, Story, Task, Bug). Use when the user asks to slice, split, decompose, or refine an item, mentions Split Poker, INVEST, or wants to vote on slicing dimensions. The skill connects to Jira via the user-atlassian MCP, ingests the source item plus its linked Confluence pages, attachments, and related issues, runs a multi-voter dimension vote, then runs up to N rounds (default 3) — round R asks the team for the concrete VALUES of the R-th-place dimension, with a continue/stop gate after each round. The final stories are the CARTESIAN PRODUCT of the chosen value sets (e.g. 3 roles × 2 rules × 4 steps = 24 leaves). For each leaf the agent suggests a coherent summary and a functional scenario (Gherkin), then asks the user to confirm. Persistence is hierarchy-aware: Phase/Feature → Epic, Epic → Story/Dev-Task/Task, level-0 → siblings of the source under the same parent. Per-leaf issue-type suggestions (Story / Development Task / Task / Bug / Spike) can be overridden. Functional scenarios land as XRay Test issues when XRay is fully installed, otherwise inside the leaf's Acceptance Criteria field. Nothing is written to Jira before explicit user approval.
---

# Stories Slicer

A Cursor-assisted facilitator for collaborative item slicing. The agent plays the role of the Split Poker facilitator: it pulls an item and its linked context from Jira, runs a vote on slicing dimensions, then asks the team round by round for the **concrete values** of the top-voted dimensions (steps, roles, severities, …). The final leaves are the **Cartesian product** of the value sets — e.g. roles {a, b, c} × rules {d, e} × steps {f, g, h, i} = 24 leaves. Each leaf gets a coherent summary, a functional scenario, and an issue-type suggestion before anything is created in Jira.

## When to activate

Activate when the user says any of: "slice this story / epic / phase / feature", "split this [JIRA-123]", "story slicing session", "split poker", "decompose this item", "vote on slicing dimensions", "draft BDD for these stories", "break this down into Stories / Dev Tasks".

## Configuration

The skill has one runtime knob:

- **`MAX_DIMENSIONS`** (default `3`, accepted range `1..3`) — the maximum number of dimensions the team can vote into the slicing axes. Each accepted dimension contributes one round of value-elicitation. Total leaf count equals the product of the value-set sizes across all rounds the team kept.

The user may override at session start (*"slice with up to 2 dimensions only"*) — store the chosen value and use it consistently in phase 3 (vote tally cut-off) and the per-round logic.

## Session phases

Track progress with this checklist (copy it into your reply when you start, update as you go):

```
Slicing session for: <ISSUE_KEY>
- [ ] Phase 0 — Pre-flight (Jira connection)
- [ ] Phase 1 — Select project & item, ingest linked context, classify hierarchy
- [ ] Phase 2 — Roster of voters
- [ ] Phase 3 — Vote on dimensions (top MAX_DIMENSIONS win)
- [ ] Phase 4 — Round 1: values of dimension #1 → continue or stop?
- [ ] Phase 5 — Round 2: values of dimension #2 (only if user said "continue")
- [ ] Phase 6 — Round 3: values of dimension #3 (only if user said "continue")
- [ ] Phase 7 — Build Cartesian product → per-leaf summary, issue type, functional scenario
- [ ] Phase 8 — Save Markdown + JSON draft
- [ ] Phase 9 — Approve → persist (hierarchy-aware) → handle source disposition
```

Never skip phases 0–3 or 7–9. Phases 5 and 6 (rounds 2 and 3) are **gated by an explicit "continue" answer** at the end of the previous round — if the team says "stop", jump straight to phase 7 and build the product with whatever rounds you have. Never persist anything to Jira before phase 9 with an explicit "yes, create" confirmation.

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

Once all votes are in, tally and rank. The **top `MAX_DIMENSIONS`** dimensions win and become the slicing axes — one round per kept dimension. Tie-breaking for the cut-off rank (i.e. the `MAX_DIMENSIONS`-th place):

1. Ask the tied voters to re-vote between the tied options only (single-voter ranked tie-break).
2. If still tied, the user (as session lead) picks.

Print the final ranking before moving on, calling out which dimensions feed which round and which fell off the cut-off:

```
Vote tally (MAX_DIMENSIONS = 3):
1. #9 User Roles (3 votes) — round 1
2. #1 Workflow Steps (2 votes) — round 2
3. #2 Business Rule Variations (2 votes) — round 3
4. #4 Simple/Complex (1 vote) — out (below cut-off)
…
```

## Phase 4 — Round 1: values of dimension #1

Each round elicits the cut-point **values** of one winning dimension — not children. The agent does **not** generate any candidate stories during rounds; stories are built later in phase 7 as the Cartesian product of all confirmed value sets.

Run the same three-step pattern in every round (4, 5, 6 below):

1. Read the dimension's slicing-question from [DIMENSIONS.md](DIMENSIONS.md) (the "*Try #N!*" card body).
2. **Suggest 3–8 candidate values** for the dimension, grounded in:
   - The source description and AC.
   - The **Linked context** captured in phase 1 (Confluence pages, attachments, related issues). Quote the source verbatim when a value comes from there: *"…from linked Confluence page *Support Charter*: 'tiers L1 / L2 / L3 with platform handoff'…"*.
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

3. Present the suggestions as a numbered list with a one-line rationale each. Ask:

   > "Which values of `<dimension name>` should we slice along? You can keep, edit, add, remove, or merge any value. Reply with the final set — one short label per kept value."

   Lock the confirmed value set as `values_dim_<rank> = [v1, v2, …]` in the working draft.

**End-of-round continue/stop gate** *(skip if this was the last allowed round, i.e. round = `MAX_DIMENSIONS`)*:

Before asking the gate question, run a quick **dimension-quality smell check** on the values just confirmed and recommend stopping if any of these are true:

- **Quantitative-only variation** — the values differ only by a numeric parameter (SLA timer, threshold, batch size, retry count), not by qualitative behaviour. *Example:* round 3 values `P1 (15 min)`, `P2 (4 h)`, `P3 (1 day)` — same flow, just different timer values. Better captured as multiple `Scenario:` rows inside one leaf than as separate leaves.
- **Near-duplicate cells expected** — the value set is orthogonal to the previous rounds in name only, and the resulting Cartesian cells will read identically except for one parameter.
- **Combinatorial blow-up** — multiplying this round in would push `N_leaves` past 30.

If any smell hits, surface it explicitly before the gate:

> "Heads up — the `<K>` values you picked for #`<rank>` only vary the SLA timer, not the user-visible behaviour. If we continue, you'll get `<N>` near-duplicate leaves. Recommend **stop** here and capture the SLA variants as Scenarios inside the existing leaves. Continue anyway, or stop and build with `<product so far>` leaves?"

Then ask the gate proper:

> "Got `<K>` values for dimension #`<rank>` (`<name>`). Continue with dimension #`<rank+1>` (`<next name>`), or stop here and start building the `<product so far>` final stories?"

- On **stop**, skip directly to **phase 7** with whatever value sets are locked.
- On **continue**, proceed to the next round.

If the team rejects all candidate values, that signals the wrong dimension was picked — re-open the conversation with the user before continuing.

## Phase 5 — Round 2: values of dimension #2 *(only if user said "continue" in phase 4)*

Apply the **same three-step pattern** as phase 4 to the **#2 winning dimension**. The value space is independent of round 1 — round 2 does **not** branch per round-1 value. You ask once for the values of dimension #2 globally; the cross-product comes later.

End with the same continue/stop gate (now offering dimension #3, or stop and build).

## Phase 6 — Round 3: values of dimension #3 *(only if user said "continue" in phase 5)*

Apply the same pattern to the **#3 winning dimension**. This is the last round (since `MAX_DIMENSIONS` defaults to 3) — no continue/stop gate at the end. After confirming the third value set, proceed to phase 7.

## Phase 7 — Build the Cartesian product, draft scenarios

### 7.1 Build the leaf list

The leaves are the Cartesian product of every confirmed value set:

```
leaves = values_dim_1 × values_dim_2 × … × values_dim_R
N_leaves = ∏  | values_dim_i |
```

Worked example (matches the user's reference scenario):

```
values_dim_1 = [a, b, c]    (3 values for #9 User Roles)
values_dim_2 = [d, e]       (2 values for #1 Workflow Steps)
values_dim_3 = [f, g, h, i] (4 values for #2 Business Rule Variations)

→ N_leaves = 3 × 2 × 4 = 24
→ leaves   = (a,d,f), (a,d,g), …, (c,e,i)
```

If `N_leaves > 30`, **warn the user** and offer to drop the lowest-impact dimension or trim values: *"That's `<N>` leaves — confidence drops with size. Want to drop dimension #`<rank>` or trim a value set first? (yes / no, proceed)"*. On *no, proceed*, continue without further nagging.

### 7.2 Compose a coherent summary per leaf

For each tuple `(v1, v2, …, vR)`, the agent composes a single sentence weaving the dimension values together. The composition pattern depends on the dimensions involved — common shapes:

- **#9 User Roles + #1 Workflow Steps + #2 Business Rule Variations**: *"As a `<role v1>`, I can `<verb derived from step v2>` a `<rule v3>` request"*.
- **#1 Workflow Steps + #2 Business Rule Variations + #5 Data Variations**: *"I can `<step>` a `<rule>` request for `<data kind>`"*.
- **#11 Platform Variations + #9 User Roles + #6 Interface Variations**: *"As a `<role>` on `<platform>`, I can use the `<interface>`"*.

Whatever the shape, every leaf summary must:

- Mention every dimension value in the tuple **explicitly** (so the leaf is traceable to its tuple).
- Read like a complete user-visible capability — INVEST-small but valuable on its own.

**Passive-role rule** — when the role from dimension #9 is a *passive participant* in the workflow step from dimension #1 (the role doesn't *perform* the action, they're affected by it), flip the verb to passive voice:

- Active example: *"As an L1 engineer, I can **triage** a P1 request"* — L1 performs the triage.
- Passive example: *"As a customer, I can **have my** P1 request **triaged** within the 15-min SLA"* — customer doesn't triage, but is impacted by the SLA outcome of triage.

Without this rule the agent produces nonsense like *"As a customer, I can triage a P1 request"*. Apply it in three common cases:

1. **Customer × any back-office step** (Triage, Investigate, Escalate, Patch, Audit) → passive (*"have my … triaged"*).
2. **End-user × administrative step** (Audit, Configure, Approve) → passive.
3. **Any role × a step performed by a *different* role** → passive from the affected role's viewpoint.

If passive voice produces near-duplicate cells (every passive-role leaf only differs by an SLA timer value), surface that fact in the dry-leaf review (step 7.4) and offer a fold — see step 7.4's *near-duplicate* check.

Use the **dimension's slicing question** from DIMENSIONS.md and the **Linked context** as composition aids. Don't over-engineer wording — the user will refine each one in step 7.4.

### 7.3 Suggest an issue type per leaf

Apply the same logic that phase 9.1 used to use, but per leaf instead of per tree node. See **phase 9.1** below for the suggestion rules — the agent fills in `issueType` on every leaf in the draft *now* so it's part of the artefact the user reviews.

### 7.4 Draft a functional scenario per leaf, fold near-duplicates, ask for confirmation

For each leaf, the agent **drafts** one functional scenario (Gherkin) based on the leaf's tuple, the source description, and the Linked context. See [BDD_TEMPLATES.md](BDD_TEMPLATES.md) for the exact Gherkin shape. Keep each draft to one `Feature` block with:

- A `Background:` capturing what's true for the whole leaf.
- One `Scenario:` describing the leaf's main behavior — happy by default, unhappy if the tuple contains an unhappy-flavoured value (e.g. dimension #10 = *unhappy*, or a P1/error-case rule).
- More Scenarios are welcome but not required.

**Near-duplicate fold check** — before showing the leaves to the user, scan for groups of leaves whose composed summaries differ only by one quantitative parameter (SLA timer, threshold). For every such group, propose a fold:

> "Leaves `9a1d2f`, `9a1d2g`, `9a1d2h`, `9a1d2i` only differ by SLA timer value (`15 min`, `4 h`, `1 day`, `n/a`). Propose folding into one leaf `9a1d` *'As a customer, I can have my request triaged within the SLA defined for its severity'* with 4 Scenarios — one per severity timer. Accept the fold, keep them separate, or partial-fold? (fold / keep / partial:`<list>`)"

On *fold*: replace the group with one merged leaf carrying every Scenario. On *keep*: continue as-is. On *partial*: fold the explicitly-listed ids, keep the rest. Record the user's decision in the draft.

After folds are applied, show all (remaining) leaves in a single batch — a numbered list with `[N] <composed summary> — issue type: <type> — proposed scenario: <Feature title>`. Then ask:

> "For each leaf, accept the proposed scenario, edit it, replace it, or skip (mark as `[needs scenario later]`). Reply with the leaf number and your decision; you can do them in any order. Send `accept all` to lock every proposed scenario in one go."

Iterate until every leaf has `accepted | edited | replaced | skipped` recorded. **Do not** proceed to phase 8 with leaves still in `proposed` (un-reviewed) state.

### 7.5 Persistence target per leaf (recap from phase 1)

- **XRay Cucumber mode** — every Scenario in the leaf's Feature becomes one XRay `Test` issue linked to the leaf with link type `Test`. Multiple Scenarios = multiple Test issues.
- **AC-Gherkin mode** — the entire `Feature` block (with all its Scenarios) is written into the leaf's Acceptance Criteria field at create time. No Test issues.

Skipped leaves (`[needs scenario later]`) get an empty AC in AC-Gherkin mode — record this gap explicitly so the team can backfill after creation.

## Phase 8 — Save the draft

Write two files to `slicing-sessions/<YYYY-MM-DD>-<ISSUE_KEY>/`:

1. `tree.md` — human-readable Markdown rendering using [DRAFT_TEMPLATE.md](DRAFT_TEMPLATE.md). Include:
   - Source issue (key, link, summary, hierarchy level, parent).
   - Linked context (Confluence pages, attachments, related issues).
   - Modes (BDD persistence + slicing).
   - Voter roster.
   - Vote tally.
   - Confirmed value sets per round.
   - **Leaves table** — one row per Cartesian-product tuple, with: tuple, composed summary, issue type, scenario status, drafted scenario.
   - Persistence plan and (after phase 9) persistence log.
2. `tree.json` — machine-readable companion. Schema (note: no recursive `children` — the model is now flat):

   ```json
   {
     "source": { "key": "ABC-123", "summary": "...", "url": "...", "hierarchyLevel": 1, "parent": null },
     "modes": { "bdd": "AC-Gherkin", "slicing": "down-one" },
     "voters": ["Alice", "Bob"],
     "tally": [{ "rank": 1, "dimension": 9, "name": "User Roles", "votes": 3 }],
     "rounds": [
       { "rank": 1, "dimension": 9, "values": ["a", "b", "c"] },
       { "rank": 2, "dimension": 1, "values": ["d", "e"] },
       { "rank": 3, "dimension": 2, "values": ["f", "g", "h", "i"] }
     ],
     "leaves": [
       {
         "id": "9a1d2f",
         "tuple": { "9": "a", "1": "d", "2": "f" },
         "summary": "...",
         "issueType": "Story",
         "scenarioStatus": "accepted",
         "scenario": "Feature: ...\n  Scenario: ..."
       }
     ]
   }
   ```

   The `leaves[].id` convention concatenates `<dim><value>` pairs in vote order — exactly the user's reference scheme: `9a1d2f`, `9a1d2g`, … `9c1e2i`. Use the value labels (lower-cased, slug-safe) the user typed during rounds.

Both files are **drafts**. Nothing is in Jira yet.

## Phase 9 — Approve → persist (hierarchy-aware) → handle source

In the new model the tree is flat — only the **source** and its **N leaves**. There are no intermediate nodes. Phase 9 iterates the leaf list once.

### 9.1 Issue-type suggestion logic *(applied during phase 7.3, recapped here)*

For every leaf, the agent suggests one issue type; the user can override to any type in the child-level catalogue captured in phase 1.

**Down-one mode** (source was Phase / Feature / Epic):

- Leaves live at hierarchy level `source.level - 1`. Suggestions for an Epic source (children at level 0):
  - **`Story`** *(default)* — the leaf reads like a business case ("As a … I can …", customer-visible, externally testable).
  - **`Development Task`** *(only if it exists in the project)* — the leaf is **dev work requiring a peer-reviewed commit on a repo** (infrastructure change, library upgrade, migration, refactor) without a direct user-facing story.
  - **`Bug`** — the leaf is a defect fix.
  - **`Spike`** — the leaf is timeboxed research (likely when dimension #12 contributed values).
  - **`Task`** *(generic fallback)* — only when nothing above fits.
- Phase / Feature source (children at level 1): suggest **`Epic`**.
- User overrides allowed to any other type at the child level.

**Same-level mode** (source was level 0):

- Leaves default to the **source's own issue type** (Story → sibling Stories, Bug → sibling Bugs).
- User overrides allowed but not pre-suggested.

Surface each suggestion with a one-line rationale: *"Leaf 9a1d2f — suggested `Story` — customer-facing user goal with external AC."*

### 9.2 Parent assignment

- **Down-one mode**: every leaf's parent = the source. Use whichever field the create-meta exposes for the chosen child type — system `parent`, `Epic Link` (`customfield_10014`), or both.
- **Same-level mode**: every leaf's parent = the **source's parent** (pulled from `getJiraIssue` in phase 1). The source itself is *not* the parent — leaves are siblings of the source.

### 9.3 Show the final summary and ask for confirmation

Compact summary:

- Total leaves to create, broken down by issue type.
- Parent assignment (one line — same for every leaf in down-one mode; the source's parent in same-level mode).
- XRay Test count (XRay Cucumber mode only — sum of accepted Scenarios across leaves).
- Slice link count (one `Work item split` per leaf).
- Skipped leaves (count of leaves with `[needs scenario later]`).
- For same-level mode: source-disposition step queued (yes/no, options).

Ask **explicitly**:

> "Should I create these `<N>` items in Jira now? Reply 'yes, create' to proceed."

Do not proceed on any other answer.

### 9.4 Persist — strict order

1. **Create every leaf** in tuple order (`9a1d2f`, `9a1d2g`, …, `9c1e2i`). For each, call `createJiraIssue` with:
   - `projectKey`: source's project.
   - `issueTypeName`: the per-leaf value from 9.1.
   - `summary`: the composed summary from phase 7.2 (locked or edited by the user).
   - `description`: a 1–2 line restatement of the tuple (e.g. *"As `<role>`, in step `<step>`, for rule `<rule>`. Sliced from `<source key>` via dimensions #9, #1, #2."*) so the leaf is intelligible without the draft.
   - **Acceptance Criteria** field (id captured in phase 1):
     - **AC-Gherkin mode**: the locked Gherkin `Feature` block (with all its Scenarios) for this leaf. If the leaf is `[needs scenario later]`, write a placeholder line and add label `needs-gherkin`.
     - **XRay Cucumber mode**: leave AC empty (or with a `Tracked tests: <will be filled after step 3>` placeholder). The Gherkin lives in separate Test issues created in step 3.
   - **Parent**: per 9.2.
   - If the AC field could not be detected in phase 1, write the AC into `description` under an `## Acceptance Criteria` heading and add a `gherkin` label.

2. **Create the slice link** for every leaf with `createIssueLink`. Link-type preference (verify with `getIssueLinkTypes`):
   1. `Work item split` (outward `split to`, inward `split from`) — source is the *outward* side, leaf is *inward*.
   2. `Child-Issue` (outward `is parent task of`).
   3. `Relates` — last-resort fallback; warn the user.

3. **XRay Cucumber mode only** — for each leaf, for each accepted Scenario, call `createJiraIssue` with the XRay `Test` issue type and the Cucumber custom field captured in phase 1. Link each Test back to its leaf with `createIssueLink` of type `Test` (outward `tests`). In AC-Gherkin mode, **skip this step entirely**.

4. **Same-level mode only — handle the source disposition.** After all leaves are created and linked, ask:

   > "All leaves created and linked. What should I do with the original source `<KEY>`?
   > (1) Leave it as-is (recommended for traceability — split links already record the relation).
   > (2) Transition it to a closed status (`<list of names from getTransitionsForJiraIssue>`) with a comment 'Superseded by `<list of new keys>`'.
   > (3) I cannot delete via the MCP — if you want a hard delete, open `<source URL>` in your browser and use Jira's Delete action. I'll add the comment first if you'd like."

   - **Option 1** — no further action.
   - **Option 2** — call `getTransitionsForJiraIssue`; on user pick, `addCommentToJiraIssue` with the superseded comment, then `transitionJiraIssue`.
   - **Option 3** — `addCommentToJiraIssue` if requested, then surface the source URL and stop. Do **not** attempt to delete via raw HTTP.

5. After every successful creation, append the new issue key + URL to `tree.md` on that leaf's row, and append a row to the persistence-log table.

6. If any call fails, **stop**, surface the exact error, and ask whether to retry, skip, or roll back. Never silently swallow errors.

## Guardrails

- **Never** create, edit, transition, comment on, or otherwise mutate any Jira issue before phase 9 confirmation. Phases 0–8 are strictly read-only on Jira.
- **Never** invent custom field ids, issue type ids, or hierarchy levels. If detection fails, ask.
- **Never** simulate a vote on behalf of a named voter. If a voter is unavailable, the user must explicitly say so and confirm a smaller roster.
- **Never** generate any leaf during rounds 1–3. Rounds collect *values* only. Leaves are built in phase 7 as the Cartesian product of confirmed value sets.
- **Never** continue from one round to the next without an explicit user *continue* answer. *Stop* always means "build the product with what we have and create".
- **Never** exceed `MAX_DIMENSIONS` rounds (default 3). If a leaf is still too large after the last round, log it as `[needs further refinement]` and let the team re-run the skill on that leaf later.
- **Always** warn when `N_leaves > 30` and offer to drop a dimension or trim a value set before continuing. Combinatorial explosion is the most common failure mode of this approach.
- **Never** proceed past phase 7 with leaves still in `proposed` (un-reviewed) scenario state. Every leaf must be `accepted | edited | replaced | skipped` before phase 8.
- **Never** delete a Jira issue from this skill. The Atlassian MCP exposes no `deleteJiraIssue` tool — surface the source URL and let the user delete manually if they truly want a hard delete. The default is to leave the source in place; the secondary option is to transition + comment.
- **Always** keep the markdown draft up to date as the source of truth — rewrite it after every phase.
- **Always** prefer the dimension's own slicing question (from DIMENSIONS.md) when suggesting cut-point values, and **quote the Linked context** when the suggestion comes from a Confluence page or attachment.
- **Always** include every dimension value in the leaf summary so the leaf is traceable to its tuple — the canonical leaf id `<dim><value>...` (e.g. `9a1d2f`) must round-trip through `tree.json`.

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
