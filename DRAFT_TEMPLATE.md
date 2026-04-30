# Draft template — `tree.md`

Used in **phase 8** of [SKILL.md](SKILL.md). Copy this template, fill placeholders, and save to `slicing-sessions/<YYYY-MM-DD>-<ISSUE_KEY>/tree.md` in the user's repo (not in the skill folder).

The skill produces a **flat leaf list** (the Cartesian product of confirmed value sets), not a recursive tree — so the draft is structured around rounds and a leaves table, not nested headings.

Update incrementally throughout the session — the draft is the single source of truth for what the agent and the user have agreed on.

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

Captured in phase 1 — quoted by the agent when suggesting dimension values during rounds.

### Confluence pages

| Page id | Title | Source link | First lines |
|---|---|---|---|
| `123456` | "<title>" | [<url>](<url>) | First ~2 lines summarising the page… |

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

## Modes & configuration

- **`MAX_DIMENSIONS`**: `3` *(default; can be overridden at session start)*
- **BDD persistence**: `XRay Cucumber` | `AC-Gherkin`
  - **Acceptance Criteria field id**: `customfield_XXXXX`
  - **XRay Test issue type id** *(XRay Cucumber only)*: `<id or "n/a">`
  - **Cucumber/Gherkin custom field id** *(XRay Cucumber only)*: `<id or "n/a">`
- **Slicing mode**: `Down-one` (source level 1 or 2) | `Same-level` (source level 0)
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
| 1 | 9 | User Roles | 3 | Alice, Carol, Dan |
| 2 | 1 | Workflow Steps | 2 | Bob, Eve |
| 3 | 2 | Business Rule Variations | 2 | Frank, Grace |
| 4 | 4 | Simple/Complex | 1 | … *(below cut-off)* |

**Slicing axes** *(in vote order)*: #9 User Roles → #1 Workflow Steps → #2 Business Rule Variations.
**Rounds the team kept**: <1 | 2 | 3>  *(set by the continue/stop gate at the end of each round)*

## Round 1 — values of #<rank-1 dim>

> *Slicing question used*: "<question from DIMENSIONS.md>"

Suggested values (with source notes):

1. *<value-a>* — rationale / quote from Linked context.
2. *<value-b>* — …
3. *<value-c>* — …

**Confirmed values**: `[a, b, c]`  *(short slug-safe labels — these become the value letters in leaf ids)*

## Round 2 — values of #<rank-2 dim>  *(skip section if user stopped after round 1)*

…
**Confirmed values**: `[d, e]`

## Round 3 — values of #<rank-3 dim>  *(skip section if user stopped after round 2)*

…
**Confirmed values**: `[f, g, h, i]`

## Cartesian product

`N_leaves = |round 1| × |round 2| × |round 3| = 3 × 2 × 4 = 24`

If `N_leaves > 30`, the agent warned and offered a trim. The user's response is recorded here:

> *"<accept | trim — list what was dropped>"*

## Leaves

One row per Cartesian-product tuple. The `id` column concatenates `<dim><value>` pairs in vote order — exactly the user's reference scheme.

| # | Leaf id | Tuple | Summary | Issue type | Scenario | Created key |
|---|---|---|---|---|---|---|
| 1 | `9a1d2f` | (a, d, f) | "<composed summary>" | `Story` | `accepted` | *(filled in phase 9)* |
| 2 | `9a1d2g` | (a, d, g) | "<composed summary>" | `Story` | `accepted` | *(…)* |
| … | … | … | … | … | … | … |
| 24 | `9c1e2i` | (c, e, i) | "<composed summary>" | `Story` | `skipped — needs scenario later` | *(…)* |

`Scenario` legend: `proposed` (agent draft, not yet reviewed) → must move to `accepted | edited | replaced | skipped` before phase 8.

## Per-leaf scenarios *(AC-Gherkin mode)* / per-leaf Test issues *(XRay Cucumber mode)*

For each leaf, list the locked Gherkin block. In AC-Gherkin mode, each block goes verbatim into the leaf's Acceptance Criteria field. In XRay Cucumber mode, each `Scenario:` becomes one Test issue.

### `9a1d2f` — *<summary>*

```gherkin
@DIM-9 @DIM-1 @DIM-2 @leaf:9a1d2f
Feature: <summary>
  As a <role-a>
  I want <step-d-action>
  So that <value tied to rule-f>

  Background:
    Given …

  Scenario: <main behaviour>
    Given …
    When …
    Then …
```

### `9a1d2g` — *<summary>*

```gherkin
…
```

*(Repeat per leaf. Skipped leaves get a `*(no scenario yet — backfill before development)*` placeholder.)*

## Persistence plan (phase 9 preview)

- **Leaves to create**: <N> — broken down by issue type:
  - `Story`: <a>
  - `Development Task`: <b>
  - `Task`: <c>
  - `Bug`: <d>
  - `Spike`: <e>
- **Parent assignment** *(one rule, applied to every leaf)*:
  - Down-one mode: parent = `<source key>`.
  - Same-level mode: parent = `<source's parent key>`.
- **Issue links to create**: <N> of `Work item split` (source → leaf, or source's parent → leaf).
- **XRay Test issues to create** *(XRay Cucumber mode only)*: `<sum of accepted Scenarios across leaves>`. AC-Gherkin mode → 0.
- **Skipped leaves** *(no scenario yet)*: <K> — labelled `needs-gherkin` on creation.

## Source disposition (same-level mode only)

After all leaves are created and linked, the team chose:

- [ ] **Leave** the original `<SOURCE_KEY>` as-is — split links record the relation (recommended).
- [ ] **Transition + comment**: move `<SOURCE_KEY>` to `<status>` with comment "Superseded by <new keys>".
- [ ] **Manual delete**: agent will only add the comment if requested; user deletes via the Jira UI at `<SOURCE_URL>`.

## Persistence log (filled during phase 9)

| Step | Action | Result | Key / URL |
|------|--------|--------|-----------|
| 1 | createJiraIssue (`9a1d2f`, Story, parent=<source>) | OK | ABC-501 |
| 2 | createIssueLink (source → ABC-501, "split to") | OK | — |
| 3 | createJiraIssue (Test for `9a1d2f` Scenario 1) *(XRay Cucumber only)* | OK | ABC-T-501-1 |
| … | | | |
| N | transitionJiraIssue (`<SOURCE_KEY>` → `Won't Do`) *(same-level mode only)* | OK | — |
```

## Notes

- All placeholders enclosed in `<…>` must be filled. If a value is unknown, write `<TBD>` and bring it up explicitly.
- Leaf ids follow the scheme `<dim><value><dim><value>...` in vote order, using lower-case slug-safe labels — e.g. `9a1d2f`, `9a1d2g`, `9c1e2i`. They round-trip through `tree.json`.
- The Gherkin code-blocks must use a triple-backtick fence with the `gherkin` language so any reviewer's IDE highlights them.
- The `Issue type` column is decided in phase 7.3 and confirmed in phase 9.1; show the agent's suggestion + rationale, then the user's locked choice. Never silently default — always show the suggestion explicitly.
- After phase 9, the `Created key` column on every leaf row must be filled with the real Jira key.
