# Draft template — `tree.md`

Used in **phase 8** of SKILL.md. Copy this template, fill placeholders, and save to `slicing-sessions/<YYYY-MM-DD>-<ISSUE_KEY>/tree.md` in the user's repo (not in the skill folder).

Update `tree.md` incrementally throughout the session — it's the single source of truth that reflects where the conversation is. After phase 9, append the created issue keys next to each node.

```markdown
# Slicing session — <ISSUE_KEY> — <YYYY-MM-DD>

## Source

- **Issue**: [<ISSUE_KEY>](<JIRA_URL>) — *<summary>*
- **Type**: <Epic | Story | …>
- **Status**: <status>
- **Project**: <project name> (<KEY>)
- **Original description**:

  > <copy of the original description>

- **Original acceptance criteria**:

  - <AC 1>
  - <AC 2>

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

## Tree

Format: each node is a heading. Leaves get `[leaf]`. Created Jira keys (added in phase 9) are appended in `(→ ABC-456)`.

### L1 — applied dimension #6 Interface Variations

#### L1.A — As a … I can … so that …  *(→ filled after phase 9)*
- AC: …
- AC: …
- *Slicing question used*: "Is there a simple version of the interface you could do first?"

##### L2.A.1 — applied dimension #2 Business Rule Variations  *(→ …)*
- AC: …

###### L3.A.1.a — applied dimension #1 Workflow Steps `[leaf]`  *(→ …)*
- AC: …
- AC: …

###### L3.A.1.b — `[leaf]`  *(→ …)*
- AC: …

##### L2.A.2 — `[leaf]`  *(→ …)*
- AC: …

#### L1.B — …
- AC: …
- *Slicing question used*: …

##### L2.B.1 — …
…

## BDD persistence mode

Filled in phase 0 — drives how phase 7 / 9 store the Gherkin.

- **Mode**: `XRay Cucumber` | `AC-Gherkin` *(circle one)*
- **Acceptance Criteria field id** *(both modes use it for non-Gherkin AC; AC-Gherkin mode also stores Gherkin here)*: `customfield_XXXXX`
- **XRay Test issue type id** *(only used in XRay Cucumber mode)*: `<id or "n/a">`
- **Cucumber/Gherkin custom field id** *(only used in XRay Cucumber mode)*: `<id or "n/a">`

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

- Stories to create: <N> (<list of L1 + L2 + L3 nodes>)
- XRay Test issues to create: <M> *(0 in AC-Gherkin mode)*
- Issue links: <X> `Work item split` (parent → child), <Y> `Test` *(0 in AC-Gherkin mode)*

## Persistence log (filled during phase 9)

| Step | Action | Result | Key / URL |
|------|--------|--------|-----------|
| 1 | createJiraIssue (L1.A, Story, parent=<root>) | OK | ABC-501 |
| 2 | createIssueLink (root → ABC-501, "is split by") | OK | — |
| … | | | |
```

## Notes

- All placeholders enclosed in `<…>` must be filled. If a value is unknown, write `<TBD>` and bring it up explicitly.
- Keep the *exact same heading structure* (`L1.A`, `L2.A.1`, `L3.A.1.a`) — it makes the tree machine-parseable for `tree.json`.
- The Gherkin code-blocks must use a triple-backtick fence with the `gherkin` language so any reviewer's IDE highlights them.
- After phase 9, every `(→ …)` placeholder must be replaced with the real issue key.
