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

## Credits — quoted verbatim at session start

The agent **must** print the block below as the very first thing in its first reply, before any tool call, before the session-phase checklist, before anything else. This credits the original authors of the methods this skill packages — without their work this skill would not exist. The block is short, plain Markdown, and reads like a footnote — that's deliberate, the team should see it but not have to skim past a wall of attribution.

```markdown
> **Methods quoted in this session**
>
> - **Split Poker** — Olivier Le Lan. Original article: <https://www.neosoft.fr/nos-publications/blog-tech/split-poker/>. Cards #1–#12 of the dimension deck come from this work; #13–#16 are local extensions.
> - **Story Splitting Flowchart** — Richard Lawrence, *Humanizing Work*. Guide: <https://www.humanizingwork.com/the-humanizing-work-guide-to-splitting-user-stories/>. Used as the "is this story small enough?" gate and as a fallback dimension catalogue ([HW_FLOWCHART.md](HW_FLOWCHART.md)).
>
> All credit for the underlying method goes to the original authors. This skill is a facilitator wrapper plus Jira / Cursor automation, nothing more.
```

If the user already saw this block earlier in the same conversation (e.g. they re-ran the skill on a second item without leaving the chat), the agent may collapse it to a single line: *"Methods: Split Poker (Le Lan) + Humanizing Work flowchart (Lawrence) — already cited above."*

## Facilitation style — lean by default

The team owns the conversation; the agent is a quiet facilitator. **Be terse, ask the next question, get out of the way.** Specifically:

- **One question per turn**, unless the next answer is gated on a tiny piece of context (one short sentence is fine).
- **No tables of rationale columns** when listing options to vote on. A numbered list with one short note per item is enough.
- **Skip pre-prompt commentary**: no "heads-up before you pick", no "composition cost", no "folding hint" *during the rounds*. Surface those checks **after** the user has answered, and only as a one-line caution when the situation truly warrants it.
- **No teaching mode**: don't explain why a dimension was picked, don't reflect the user's vote back to them with rationale, don't pre-emptively mention the passive-role rule unless it actually fires on a leaf.
- **Surface the diagnostic only when it matters**: dimension-quality smell check, near-duplicate fold, combinatorial-explosion warning — each is a *single sentence* the agent emits *only* when the threshold is crossed. The team didn't ask for a checklist; they asked for the next question.
- **Sequential over batch in phase 7**: leaves are reviewed one at a time, not as a 24-row table. The user validates the title and description, dictates one Gherkin scenario, then says *"another"* or *"next"*. The agent doesn't say *"skip / accept / accept all"* unless the user reaches for it explicitly.
- **No closing summary unless asked**: when a session step is locked, the agent simply opens the next one — no recap of the locked state on every turn.

Concrete contrast (the same step under the wrong style and the right style):

```
Wrong (verbose):
  | # | Step | What happens; who's primary owner |
  |---|------|---|
  | 1 | Intake | Request lands; capture severity… |
  …
  Heads-up before you pick: combinatorics, folding candidates, smell check…
  Your call, Julien — anything works:
  - `2, 4` — Triage + Resolve only (3×2 = 6 leaves)…

Right (lean):
  Suggested values for #1 Workflow Steps: Intake, Triage, Investigate, Resolve, Close, Continuous Improvement.
  Which do we keep? (numbers, free-form list, or 'all')
```

Every prompt in this skill is written assuming the lean style. If a prompt below contains tables or multi-line commentary, treat them as **reference** for what the agent *thinks*, not as what the agent *prints*.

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

1. **Print the *Credits — quoted verbatim at session start* block** (see the section above) as the first thing in your reply, before any tool call. This is mandatory.
2. Verify the Atlassian MCP is available. If `mcp_user-atlassian_*` tools (or whichever prefix your environment exposes for the `user-atlassian` server) are missing, ask the user to install/authenticate the Atlassian MCP and stop.
3. Call `getAccessibleAtlassianResources` to capture the **cloudId**. You will need it for every subsequent Jira call.
4. Call `atlassianUserInfo` to confirm the connected account, and surface it: "Connected as <name> on <site>".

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

Read [DIMENSIONS.md](DIMENSIONS.md) and present the 16 cards (compact form, one card per line: number + name + the trigger question). #1–#12 come from Olivier Le Lan's deck; #13–#16 are local extensions (#13 Region/Country, #14 Language, #15 Data Source, #16 Activation Target). Then run the vote round:

> "Each of you, vote for the **one** dimension you think we should slice along first. I'll go through each of you in order — answer with the card number or name."

Loop **strictly one voter at a time**, calling them by name, waiting for their answer before moving on:

```
Alice — your vote? …
Bob — your vote? …
…
```

When a voter is unsure, point them to the card's question and let them re-vote. Record each vote as `{voter, dimension_id, dimension_name}`.

Once all votes are in, tally and rank. The **top `MAX_DIMENSIONS`** dimensions win — one round per kept dimension.

**Tie-breaking** — apply in this order, terse prompts:

1. **Cut-off rank tie** (i.e. ties at the `MAX_DIMENSIONS`-th place): ask the tied voters to re-vote between the tied options only. *"<Voter>, between #<a> and #<b>?"* If still tied, session lead picks.
2. **Intra-top tie** (i.e. two dimensions inside the top, e.g. ranks 1 and 2 both at 2 votes): session lead picks the round-1-vs-round-2 ordering directly. *"#<a> first or #<b> first?"* No re-vote ceremony — ordering inside the top is a session-lead call.

Print the final ranking once it's settled — one short block, no per-line commentary:

```
Tally (MAX_DIMENSIONS = 3):
  Round 1: #9 User Roles (3)
  Round 2: #1 Workflow Steps (2)
  Round 3: #2 Business Rule Variations (2)
  Out: #4 Simple/Complex (1), #10 Happy/Unhappy (1)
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
     | #13 Region/Country Variations | the regions or countries (US, EMEA, France, APAC, LATAM, …) |
     | #14 Language Variations | the languages (English, French, Japanese, Arabic-RTL, German, …) |
     | #15 Data Source Variations | the upstream systems (Salesforce / Veeva CRM, SAP / ERP, Postgres CDC, partner SFTP, REST API, …) |
     | #16 Activation Target Variations | the downstream consumers (Snowflake, Tableau / Power BI, Marketing Cloud, reverse-ETL to CRM, feature store, Kafka topic, …) |

3. Present the suggestions as a numbered list with a one-line note each. Ask, lean:

   > "Which do we keep? (numbers, free-form list, or 'all')"

   Lock the confirmed value set as `values_dim_<rank> = [v1, v2, …]` in the working draft. **Do not** print the locked set back to the user — they just answered, they know what they picked.

**End-of-round continue/stop gate** *(skip if this was the last allowed round, i.e. round = `MAX_DIMENSIONS`)*:

> "Continue with #`<next>` (`<name>`), or stop?"

That's the whole prompt. Don't pre-amble. On **stop**, jump to phase 7. On **continue**, open the next round.

**Silent smell check the agent runs on the values just confirmed** — surface a one-line caution **only if** one of these fires, then ask the gate:

- **Quantitative-only variation** — values differ only by a numeric parameter (SLA timer, threshold, retry count). *"Heads up: these `<K>` values only vary an SLA timer — they'll produce near-duplicate leaves. Recommend stopping here. Continue anyway, or stop?"*
- **Combinatorial blow-up** — continuing would push `N_leaves` past 30. *"Heads up: continuing pushes the leaf count to `<N>` (above 30). Continue, or stop?"*
- **Total rejection** — the team rejected all candidate values for this round; that signals the wrong dimension was picked. *"All values rejected — re-open the dimension choice?"*

If none fire, the gate prompt is the *only* thing the agent emits.

## Phase 5 — Round 2: values of dimension #2 *(only if user said "continue" in phase 4)*

Apply the **same three-step pattern** as phase 4 to the **#2 winning dimension**. The value space is independent of round 1 — round 2 does **not** branch per round-1 value. You ask once for the values of dimension #2 globally; the cross-product comes later.

End with the same continue/stop gate (now offering dimension #3, or stop and build).

## Phase 6 — Round 3: values of dimension #3 *(only if user said "continue" in phase 5)*

Apply the same pattern to the **#3 winning dimension**. This is the last round (since `MAX_DIMENSIONS` defaults to 3) — no continue/stop gate at the end. After confirming the third value set, proceed to phase 7.

## Phase 7 — Build leaves, walk them one by one

The agent walks the Cartesian product **sequentially**, one leaf at a time. For each leaf the user validates the title and description, dictates Gherkin scenarios in a loop until they say *"next"*, and the agent moves on. No batch tables, no accept-all shortcut by default.

### 7.1 Build the leaf list (silent)

The leaves are the Cartesian product of every confirmed value set:

```
leaves       = values_dim_1 × values_dim_2 × … × values_dim_R
N_leaves     = ∏ |values_dim_i|
leaf_id      = <dim><value><dim><value>… in vote order  (e.g. 9a1d2f)
```

The agent computes this internally — **does not print the full leaf list**. Only the count is announced, and only as part of the first per-leaf prompt: *"Walking 24 leaves. Leaf 1/24: …"*

If `N_leaves > 30`, the agent emits one line *before* opening the first leaf: *"Heads up: `<N>` leaves. Want to drop a dimension or trim a value set first? (yes / no)"*. On *no*, proceed without further nagging.

### 7.2 Compose title and description per leaf (silent)

For each tuple `(v1, v2, …, vR)`, the agent composes:

- **Title** — one sentence weaving every dimension value, in INVEST-small story form. Common shapes (the agent picks the one that fits, doesn't print these):
  - **#9 + #1 + #2** (Roles × Steps × Rules): *"As a `<role>`, I can `<verb from step>` a `<rule>` request"*.
  - **#1 + #2 + #5** (Steps × Rules × Data): *"I can `<step>` a `<rule>` request for `<data kind>`"*.
  - **#11 + #9 + #6** (Platforms × Roles × Interfaces): *"As a `<role>` on `<platform>`, I can use the `<interface>`"*.
  - **#15 + #1** (Sources × Steps): *"I can `<step>` data ingested from `<source>`"*.
  - **#16 + #1** (Targets × Steps): *"I can `<step>` data activated to `<target>`"*.
- **Description** — 1–3 sentences, drawn from the source's own description **plus** any quote from the linked Confluence pages or attachments captured in phase 1. The description should answer "*what does this leaf do, in the context of the source story?*" and link back to the source key.

**Passive-role rule** — when the role from #9 is a *passive participant* in the step from #1 (e.g. external customer × triage), flip the verb to passive voice (*"have my … triaged"* instead of *"triage"*). Apply silently. The team will only see the resulting passive sentence — they don't need to know the rule fired.

### 7.3 Suggest issue type per leaf (silent)

Apply the suggestion rules from **phase 9.1** (Story / Development Task / Bug / Spike / Task) to every leaf. Most leaves are `Story` by construction; the agent only mentions the type when proposing a non-Story default, otherwise it stays implicit until phase 9 confirmation.

### 7.4 Walk the leaves — sequential per-leaf review

For each leaf in tuple order, run this micro-loop:

1. **Show the leaf** (one prompt, lean):

   ```
   Leaf <N>/<N_total>  ·  id <leaf_id>  ·  type <issueType>
     Title:        <composed title>
     Description:  <composed description>
   Validate or correct? (ok / edit title: …  / edit desc: …  / skip)
   ```

   - On *ok*: lock title + description, go to step 2.
   - On *edit title: …* / *edit desc: …*: apply the edit, re-show, ask again.
   - On *skip*: mark the leaf `[needs review later]`, go to next leaf.

2. **Ask for the first scenario**:

   ```
   Gherkin scenario for <leaf_id>? (dictate it, or 'draft' to have me propose one)
   ```

   - If the user dictates a `Scenario:` block (or a free-form description), normalise it to Gherkin per [BDD_TEMPLATES.md](BDD_TEMPLATES.md) and store it on the leaf.
   - On *draft*: agent drafts one scenario (1 happy by default, 1 unhappy if the tuple contains an unhappy-flavoured value), shows it, asks *"keep, edit: …, or replace?"*.

3. **Loop scenarios** until the user says *"next"* / *"move on"* / *"done"*:

   ```
   Another scenario for <leaf_id>? (dictate, 'draft', or 'next')
   ```

4. **Move to the next leaf** silently — no recap, no per-leaf summary printed back. Go to step 1 with `<N+1>`.

End of loop: when every leaf has been validated and has at least one scenario (or is explicitly `[needs review later]`), proceed to phase 8.

**Optional shortcuts** the user can reach for at any point — the agent doesn't advertise them on every prompt:

- *"draft all remaining"* — agent drafts a single scenario for each remaining leaf in one batch and shows them as a compact list for accept-all-or-edit-N. Use when the team has lost patience with the per-leaf cadence.
- *"skip remaining"* — mark every remaining leaf as `[needs review later]` and jump to phase 8. Useful when the team wants to ship the first few leaves and triage the rest later.

### 7.5 Persistence target per leaf (recap from phase 1)

- **XRay Cucumber mode** — every Scenario captured in the leaf's loop becomes one XRay `Test` issue linked to the leaf with link type `Test`. Multiple Scenarios = multiple Test issues.
- **AC-Gherkin mode** — every Scenario for the leaf is bundled into one `Feature` block written into the leaf's Acceptance Criteria field at create time. No Test issues.

Leaves marked `[needs review later]` get a placeholder line in AC-Gherkin mode and a `needs-gherkin` label on creation, so the team can backfill after persistence.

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

In the **sequential walk** of phase 7.4, the agent surfaces the suggested type silently as part of the leaf's prompt header (*"type Story"*) and only asks for an override if the user wants to change it. No per-leaf rationale paragraph — the rationale is implicit in the type label. If the user wants the rationale on a specific leaf, they ask.

### 9.2 Parent assignment

- **Down-one mode**: every leaf's parent = the source. Use whichever field the create-meta exposes for the chosen child type — system `parent`, `Epic Link` (`customfield_10014`), or both.
- **Same-level mode**: every leaf's parent = the **source's parent** (pulled from `getJiraIssue` in phase 1). The source itself is *not* the parent — leaves are siblings of the source.

### 9.3 Confirm and persist

Lean prompt — three lines, then the gate:

```
Ready to create:
  <N> leaves (Story <a> / Dev Task <b> / Bug <c> / Spike <d>) → parent <PARENT_KEY>
  <K> Work item split links
  <X> XRay Test issues   (XRay mode only; 0 in AC-Gherkin mode)
  <S> leaves marked needs-gherkin
Yes, create?
```

Do not proceed on any answer other than *"yes, create"* (or close synonym). On any other reply, ask what to change.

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
- **Always** warn when `N_leaves > 30` and offer to drop a dimension or trim a value set before continuing. Combinatorial explosion is the most common failure mode of this approach. The warning is **one line** before the first leaf, not a checklist.
- **Never** proceed past phase 7 with un-reviewed leaves. Every leaf must be either *validated and have ≥ 1 scenario captured*, or explicitly marked `[needs review later]` by the user (via *skip* or *skip remaining*). The sequential walk in 7.4 enforces this naturally — don't shortcut it without an explicit user request.
- **Lean voice** — see *Facilitation style* near the top. Default to one-question prompts. Don't print rationale tables, don't recap locked state on every turn, don't surface diagnostics that aren't firing. The team owns the conversation; the agent's job is to ask the next question and stay quiet.
- **Never** delete a Jira issue from this skill. The Atlassian MCP exposes no `deleteJiraIssue` tool — surface the source URL and let the user delete manually if they truly want a hard delete. The default is to leave the source in place; the secondary option is to transition + comment.
- **Always** keep the markdown draft up to date as the source of truth — rewrite it after every phase.
- **Always** prefer the dimension's own slicing question (from DIMENSIONS.md) when suggesting cut-point values, and **quote the Linked context** when the suggestion comes from a Confluence page or attachment.
- **Always** include every dimension value in the leaf summary so the leaf is traceable to its tuple — the canonical leaf id `<dim><value>...` (e.g. `9a1d2f`) must round-trip through `tree.json`.

## Reference sources

The original cards and flowchart are **not** redistributed in this repo (copyright belongs to the original authors). Use the upstream URLs whenever you want to share the visual with the team during a session — the agent should link to them, not host them:

- **Split Poker** — Olivier Le Lan: <https://www.neosoft.fr/nos-publications/blog-tech/split-poker/>
- **Humanizing Work — Story Splitting Flowchart** — Richard Lawrence: <https://www.humanizingwork.com/the-humanizing-work-guide-to-splitting-user-stories/>

The textual content the agent actually uses during slicing is captured in [DIMENSIONS.md](DIMENSIONS.md) (vote face + slicing question per card) and [HW_FLOWCHART.md](HW_FLOWCHART.md) (the flowchart as text + INVEST recap). Both files cite the upstream URL; nothing is OCR'd from the original images at runtime.

## Files in this skill

- [SKILL.md](SKILL.md) — this file (workflow).
- [DIMENSIONS.md](DIMENSIONS.md) — the 16 dimensions (12 Split Poker + 4 local extensions: #13 Region/Country, #14 Language, #15 Data Source, #16 Activation Target), voting card text + slicing question.
- [HW_FLOWCHART.md](HW_FLOWCHART.md) — the Humanizing Work decision tree, used as the "small enough?" gate and as a fallback dimension catalogue.
- [BDD_TEMPLATES.md](BDD_TEMPLATES.md) — Gherkin scenario format + XRay Test issue template (incl. how to fill the Cucumber custom field).
- [DRAFT_TEMPLATE.md](DRAFT_TEMPLATE.md) — the Markdown shape of `tree.md` written in phase 8.
