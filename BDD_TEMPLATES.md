# BDD Templates — Gherkin & XRay Test Issues

Used in **phase 7** (draft Gherkin) and **phase 9** (create XRay Test issues in Jira).

## Gherkin scenario format

One scenario = one independent test = one XRay Test issue.

Strict structure:

```gherkin
Feature: <Leaf story summary>
  As a <role>
  I want <capability>
  So that <value>

  Background:
    Given <pre-condition shared by all scenarios in this feature>

  Scenario: <Concrete, behavior-focused title>
    Given <state>
    And <state>
    When <action>
    Then <observable outcome>
    And <observable outcome>
```

Rules the agent must respect when drafting:

- One Scenario per discrete behavior. No `Scenario Outline` unless the test data is genuinely a table of equivalent rows.
- Titles describe the **behavior**, not the test ("User logs in successfully", not "Test login").
- Steps describe **observable** state and outcomes — not implementation details (no DB rows, no HTTP status codes unless the user-visible API is the contract under test).
- Use the present tense in `Given`, the present tense in `When`, the present or future in `Then`.
- Each Scenario must be runnable independently. Anything shared lives in `Background`.

### Minimum coverage per leaf

A leaf is one tuple from the Cartesian product (e.g. `9a1d2f` = role *a*, step *d*, rule *f*). Coverage rules:

- **1 happy-path Scenario** — required.
- **1 unhappy-path Scenario** — required when **any** dimension in the tuple implies one:
  - **#10 Happy/Unhappy** if the tuple value is the *unhappy* bucket → unhappy mandatory.
  - **#2 Business Rule Variations** when the rule value names a failure / edge case (e.g. *P1*, *expired card*).
  - **#8 Operations (CRUD)** for delete / forbidden actions → at least one negative.
  - **#5 Data Variations** when the data class has known invalid forms.
- **More Scenarios** are welcome but not required — the leaf is *already* the smallest cut, so don't re-introduce fan-out by stacking many Scenarios.

### Tagging

Use Gherkin tags for traceability and XRay metadata. Because each leaf sits at the intersection of every kept dimension, tag for **all** of them — not just one:

- `@DIM-<N>` — one tag per dimension that contributed to this leaf (e.g. `@DIM-9 @DIM-1 @DIM-2`).
- `@leaf:<leaf-id>` — the canonical leaf id from `tree.json` (e.g. `@leaf:9a1d2f`). Survives even before the Jira key is known.
- `@story:<KEY>` — the leaf story's Jira key (filled after phase 9 creation, then back-edited).
- `@severity:critical|high|medium|low` — optional, for triage.

```gherkin
@DIM-9 @DIM-1 @DIM-2 @leaf:9a1d2f @story:ABC-456
Scenario: L1 engineer triages a P1 incident at intake
  ...
```

## Persistence modes

The skill runs in one of two modes, chosen at the end of phase 0 based on what the Jira instance exposes. This decides where the Gherkin lives.

### Mode A — XRay Cucumber mode

Used when **both** are detected on the project:

1. The XRay **`Test`** issue type, *and*
2. A Cucumber/Gherkin custom field on that Test type.

In this mode, **one Gherkin Scenario = one `Test` issue** linked to its leaf story with the `Test` link type (outward `tests`).

### Mode B — AC-Gherkin mode (default fallback)

Used when **either** of the above is missing — including the common case where the XRay issue types are enabled but the XRay app's custom fields are not (e.g. `sanofi.atlassian.net / AIA`).

In this mode:

- **No Test issues are created.**
- Every Scenario for a given leaf is bundled into a single fenced ```gherkin``` block.
- That block is written into the leaf story's **Acceptance Criteria** custom field at create time, **after** the standard bullet AC list.
- Warn the user once (in phase 0) that this mode is in effect.

If even the Acceptance Criteria field can't be detected on the Story type, write the same content into the `description` field under an `## Acceptance Criteria` heading and add a `gherkin` label.

### Fields the agent must populate (Mode A only)

| Field | Source | Notes |
|---|---|---|
| `project` | root project key | Same project as the leaf story. |
| `issuetype` | XRay Test type id | Captured in SKILL phase 0. |
| `summary` | `Scenario:` title | Prefix with the leaf story key when known: `[ABC-456] Editor approves a draft …` |
| `description` | optional | A 1-2 line context. Skip if the Scenario is self-explanatory. |
| **Test Type** custom field | `Cucumber` | Custom field id captured in phase 0 (commonly named "Test Type"). |
| **Cucumber Test** / **Gherkin Test Definition** custom field | full Scenario body **including the `Scenario:` line and tags** | Custom field id captured in phase 0. |
| **Cucumber Test Type** custom field | `Scenario` (or `Scenario Outline` when applicable) | Some XRay editions split type into a second field — populate if present. |
| `labels` | dimension tag (`split-poker-N`) | Optional but useful. |

If any of these custom field ids could not be detected in phase 0, **stop** and ask the user. Do not guess `customfield_10000`-style ids.

### Linking the Test to the Story (Mode A only)

After creating the Test issue, link it to the parent leaf story with `createIssueLink`:

- Preferred link type: **`Test`** (outward `tests`, inward `is tested by`). On Jira Cloud this is typically the singular `Test` link type — verify with `getIssueLinkTypes` before calling.
- If `Test` is not available in the instance's `getIssueLinkTypes` output, fall back to **`Relates`** and warn the user that XRay automation may not pick up the relation.

In Mode B (AC-Gherkin) there is nothing to link — the Gherkin lives on the story itself.

### Example payloads

#### Mode A — XRay Cucumber mode

For a leaf story `ABC-456` with one Scenario:

```json
{
  "cloudId": "<from phase 0>",
  "projectKey": "ABC",
  "issueTypeName": "Test",
  "summary": "[ABC-456] Content manager publishes a draft directly",
  "additionalFields": {
    "customfield_XXXXX_TestType": "Cucumber",
    "customfield_XXXXX_CucumberTestType": "Scenario",
    "customfield_XXXXX_GherkinDefinition": "@DIM-1 @story:ABC-456\nScenario: Content manager publishes a draft directly\n  Given I am signed in as a content manager\n  And I have a draft article titled \"Q4 launch\"\n  When I click \"Publish\"\n  Then the article is visible on the public homepage\n  And the article's status is \"Published\""
  },
  "labels": ["split-poker-1"]
}
```

Replace `customfield_XXXXX_*` placeholders with the actual ids captured in phase 0.

Then link the Test back to the leaf story:

```json
{
  "cloudId": "<from phase 0>",
  "type": "Test",
  "inwardIssueKey": "ABC-456",
  "outwardIssueKey": "<key returned by createJiraIssue>"
}
```

Direction follows `getIssueLinkTypes`: outward `tests`, inward `is tested by` — so the **Test issue** is the *outward* side and the **story** is the *inward* side. Verify with `getIssueLinkTypes` first because some instances rename the link.

#### Mode B — AC-Gherkin mode

No separate Test issue. Instead, the leaf story is created with both bullet AC **and** the Gherkin block in its Acceptance Criteria field. Example for the same story (here using `customfield_10042` as observed on `sanofi.atlassian.net / AIA`):

```json
{
  "cloudId": "<from phase 0>",
  "projectKey": "ABC",
  "issueTypeName": "Story",
  "summary": "Content manager publishes a draft directly to the corporate website",
  "additionalFields": {
    "description": "As a content manager, I can publish a news story directly to the corporate website so I don't need a reviewer for breaking-news content.",
    "customfield_10042": "**Acceptance criteria**\n\n- Editor sees a 'Publish' button on every draft they own.\n- Clicking 'Publish' moves the article to status 'Published' immediately.\n- The article appears on the public homepage within 5 seconds.\n\n**Gherkin scenarios** (XRay Cucumber field unavailable — scenarios live here)\n\n```gherkin\n@DIM-1 @story:ABC-456\nFeature: Content manager publishes a draft directly\n  As a content manager\n  I want to publish a draft straight to the homepage\n  So that breaking news ships without a reviewer\n\n  Background:\n    Given I am signed in as a content manager\n    And I have a draft article titled \"Q4 launch\"\n\n  Scenario: Direct publish appears on the homepage\n    When I click \"Publish\"\n    Then the article is visible on the public homepage\n    And the article's status is \"Published\"\n\n  Scenario: Already-published article cannot be re-published\n    Given the article \"Q4 launch\" is already published\n    When I open it\n    Then the \"Publish\" button is disabled\n```"
  },
  "labels": ["split-poker-1", "gherkin"]
}
```

Notes:

- The exact `customfield_10042` id is **per-instance** — never hard-code it; always pull it from the field-meta call in phase 0.
- All Scenarios for a leaf go in the **same** AC block (one `Feature` + many `Scenario`s), not separate fields.
- If the AC custom field can't be located, write the same block into `description` instead and tag with `gherkin`.

## Quality checks before persisting

For every drafted Scenario, verify:

- [ ] Title describes a behavior, not a test action.
- [ ] Given / When / Then ordering is respected. No When before Given. No Then before When.
- [ ] No implementation details leaking into steps (no SQL, no internal class names, no HTTP codes unless contractually visible).
- [ ] Scenario passes the **independence** check: starting from a fresh state, only the steps in `Background` + this Scenario are required to reach the assertions.
- [ ] Tags are applied (`@DIM-N`, `@story:<KEY>`).

If a Scenario fails any check, fix it in `tree.md` *before* phase 9.
