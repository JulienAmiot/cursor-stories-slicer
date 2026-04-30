# Draft template — `tree.md`

Used in **phase 8** of SKILL.md. Copy this template, fill placeholders, and save to `slicing-sessions/<YYYY-MM-DD>-<ISSUE_KEY>/tree.md` in the user's repo (not in the skill folder).

Update `tree.md` incrementally throughout the session — it's the single source of truth that reflects where the conversation is. After phase 9, append the created issue keys next to each node.

```markdown
# Slicing session — <ISSUE_KEY> — <YYYY-MM-DD>

## Source

- **Issue**: [<ISSUE_KEY>](<JIRA_URL>) — *<summary>*
- **Type**: <Epic | Story | Phase | Feature | Task | Bug | …>
- **Hierarchy level**: <2 | 1 | 0>
- **Status**: <status>
- **Project**: <project name> (<KEY>)
- **Parent** *(needed for same-level mode)*: [<PARENT_KEY>](<URL>) — *<parent summary>* | *(none)*
- **Original description**:

  > <copy of the original description>

- **Original acceptance criteria**:

  - <AC 1>
  - <AC 2>

## Linked context

Captured in phase 1 — referenced by the agent when suggesting dimension values.

### Confluence pages

| Page id | Title | Source link | First lines |
|---|---|---|---|
| `123456` | "<title>" | [<url>](<url>) | First ~2 lines summarizing the page… |

### Attachments on the source issue

| Filename | MIME | Size | Fetched? |
|---|---|---|---|
| `requirements.pdf` | `application/pdf` | 142 KB | yes — body folded into context |
| `screen-mock.png` | `image/png` | 88 KB | no — listed only |

### Related issues (issue links)

| Linked key | Link type | Summary |
|---|---|---|
| ABC-100 | "is blocked by" | <summary> |
| ABC-200 | "relates to" | <summary> |

## Modes

- **BDD persistence**: `XRay Cucumber` | `AC-Gherkin` *(circle one)*
  - **Acceptance Criteria field id**: `customfield_XXXXX`
  - **XRay Test issue type id** *(XRay Cucumber only)*: `<id or "n/a">`
  - **Cucumber/Gherkin custom field id** *(XRay Cucumber only)*: `<id or "n/a">`
- **Slicing**: `Down-one` (source level 1 or 2) | `Same-level` (source level 0) *(circle one)*
  - **Child level**: <0 | 1>
  - **Child catalogue**: `Story`, `Development Task`, `Task`, `Bug`, `Spike`, … *(types available at the child level on this project)*

## Voters

- Alice
- Bob
- Carol
- …

## Vote tally

| Rank | Dim # | Dimension | Votes | Voters |
|------|-------|-----------|-------|--------|
| 1 | 6 | Interface Variations | 3 | Alice, Carol, Dan |
| 2 | 2 | Business Rule Variations | 2 | Bob, Eve |
| 3 | 1 | Workflow Steps | 2 | Frank, Grace |
| 4 | 4 | Simple/Complex | 1 | … |

**Slicing axes (in order)**: #6 Interface Variations → #2 Business Rule Variations → #1 Workflow Steps.

**Slicing depth chosen by team**: <1 | 2 | 3>  *(filled at the continue/stop gate of each phase — the level at which the team said "stop")*

## Dimension values used

For each level the team kept, record the final value set the user confirmed.

### L1 (#6 Interface Variations)
1. *Simple text-input UI* — keep
2. *Fancy calendar UI* — keep
3. ~~*Voice UI*~~ — dropped at confirm time

### L2 (#2 Business Rule Variations) — applied per L1 child
- **L1.A**: P1 / P2 / P3
- **L1.B**: P1 / P2

### L3 (#1 Workflow Steps) *(only if reached)*
- **L2.A.1**: Intake / Triage / Resolve

## Tree

Format: each node is a heading. Leaves get `[leaf]`. Created Jira keys (added in phase 9) are appended in `(→ ABC-456)`. Each node also carries its chosen `issueType` (locked in phase 9.1).

### L1 — applied dimension #6 Interface Variations

#### L1.A — As a … I can … so that …  `Story`  *(→ filled after phase 9)*
- AC: …
- AC: …
- *Slicing question used*: "Is there a simple version of the interface you could do first?"
- *Value used*: "Simple text-input UI"

##### L2.A.1 — applied dimension #2 Business Rule Variations  `Story`  *(→ …)*
- AC: …
- *Value used*: "P1"

###### L3.A.1.a — applied dimension #1 Workflow Steps `[leaf]`  `Story`  *(→ …)*
- AC: …
- AC: …
- *Value used*: "Intake"

###### L3.A.1.b — `[leaf]`  `Development Task`  *(→ …)*
- AC: …
- *Value used*: "Triage" — suggested `Development Task` because this is internal queue-routing logic with peer-reviewed code, no end-user surface.

##### L2.A.2 — `[leaf]`  `Story`  *(→ …)*
- AC: …

#### L1.B — …  `Story`
- AC: …
- *Slicing question used*: …

##### L2.B.1 — …
…

## Gherkin scenarios (per leaf)

Format adapts to the mode:

- In **XRay Cucumber mode**, each Scenario becomes its own Test issue. List them under each leaf.
- In **AC-Gherkin mode**, all Scenarios for a leaf are bundled into the leaf's AC field — list them once per leaf, no separate Test issues.

### L3.A.1.a — *<leaf summary>* (→ ABC-457)

```gherkin
@DIM-1 @story:ABC-457
Feature: <leaf summary>
  As a …
  I want …
  So that …

  Background:
    Given …

  Scenario: <happy path>
    Given …
    When …
    Then …

  Scenario: <unhappy path>
    Given …
    When …
    Then …
```

*XRay Cucumber mode only* — Test issues to create:

- `[ABC-457] <happy path scenario title>` — Test, Cucumber, Scenario
- `[ABC-457] <unhappy path scenario title>` — Test, Cucumber, Scenario

*AC-Gherkin mode only* — the Feature block above is concatenated to the leaf's AC field at create time; no extra issues.

### L3.A.1.b — …

```gherkin
…
```

## Persistence plan (phase 9 preview)

- **Items to create**: <N> total — broken down by issue type:
  - `Story`: <a>
  - `Development Task`: <b>
  - `Task`: <c>
  - `Bug`: <d>
  - `Spike`: <e>
  - …
- **By level**: L1=<i>, L2=<j>, L3=<k>
- **Parent assignments**:
  - Down-one mode: L1 parent = `<source>`; L2 parent = its L1 ancestor; L3 parent = its L2 ancestor.
  - Same-level mode: every new item's parent = `<source.parent>`.
- **XRay Test issues to create**: <M> *(0 in AC-Gherkin mode)*
- **Issue links**: <X> `Work item split` (parent → child), <Y> `Test` *(0 in AC-Gherkin mode)*

## Source disposition (same-level mode only)

After all children are created and linked, the team chose:

- [ ] **Leave** the original `<SOURCE_KEY>` as-is — split links record the relation (recommended).
- [ ] **Transition + comment**: move `<SOURCE_KEY>` to `<status>` with comment "Superseded by <new keys>".
- [ ] **Manual delete**: agent will only add the comment if requested; user deletes via the Jira UI at `<SOURCE_URL>`.

## Persistence log (filled during phase 9)

| Step | Action | Result | Key / URL |
|------|--------|--------|-----------|
| 1 | createJiraIssue (L1.A, Story, parent=<root>) | OK | ABC-501 |
| 2 | createIssueLink (root → ABC-501, "split to") | OK | — |
| … | | | |
| N | transitionJiraIssue (`<SOURCE_KEY>` → `Won't Do`) *(same-level mode only)* | OK | — |
```

## Notes

- All placeholders enclosed in `<…>` must be filled. If a value is unknown, write `<TBD>` and bring it up explicitly.
- Keep the *exact same heading structure* (`L1.A`, `L2.A.1`, `L3.A.1.a`) — it makes the tree machine-parseable for `tree.json`.
- The Gherkin code-blocks must use a triple-backtick fence with the `gherkin` language so any reviewer's IDE highlights them.
- The `issueType` for each node is decided in phase 9.1; show the agent's suggestion + rationale, then the user's locked choice. Never silently default — always show the suggestion explicitly.
- After phase 9, every `(→ …)` placeholder must be replaced with the real issue key.
