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

### Minimum coverage per leaf story

- 1 happy-path Scenario.
- 1 unhappy-path Scenario when the leaf came from a dimension that implies one:
  - **#10 Happy/Unhappy** → mandatory unhappy.
  - **#2 Business Rule Variations** → one Scenario per rule branch.
  - **#5 Data Variations** → one Scenario per data class slated for this leaf.
  - **#8 Operations (CRUD)** → at least one positive + one negative (e.g. delete forbidden when …).
  - **#11 Platform Variations** → one Scenario per platform when behavior actually differs (otherwise platform is a tag).

### Tagging

Use Gherkin tags for traceability and XRay metadata:

- `@<DIM>-N` — slicing dimension that produced the parent (e.g. `@DIM-6` for Interface Variations).
- `@story:<KEY>` — the leaf story's Jira key (filled after phase 9 creation, then back-edited).
- `@severity:critical|high|medium|low` — optional, for triage.

```gherkin
@DIM-1 @story:ABC-456
Scenario: Editor approves a draft with no comments
  ...
```

## XRay Test issue template

One Gherkin Scenario maps to one Jira issue of issue type **Test**. The exact persistence shape depends on what the Jira instance exposes — the skill picks one of two modes during phase 0:

- **Cucumber-field mode** (when XRay's Cucumber/Gherkin custom field is detected): standard XRay Cucumber test, with the Scenario body in the dedicated field.
- **Description-fallback mode** (when only the `Test` issue type exists but no Cucumber custom field is exposed — common when XRay issue types are enabled without the XRay app's custom fields): the Test issue carries the Gherkin in its **`description`** field inside a fenced ```gherkin``` block, plus a `gherkin` label for discoverability.

Both modes keep the traceability link `Test` (outward `tests`) from each Test issue to its parent leaf story.

### Fields the agent must populate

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

### Linking the Test to the Story

After creating the Test issue, link it to the parent leaf story with `createIssueLink`:

- Preferred link type: **`Test`** (outward `tests`, inward `is tested by`). On Jira Cloud this is typically the singular `Test` link type — verify with `getIssueLinkTypes` before calling.
- If `Test` is not available in the instance's `getIssueLinkTypes` output, fall back to **`Relates`** and warn the user that XRay automation may not pick up the relation.

### Example payloads

**Cucumber-field mode** — for a leaf story `ABC-456` with one Scenario:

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

Replace `customfield_XXXXX_*` placeholders with the actual ids captured in phase 0. Use whatever shape the `createJiraIssue` tool descriptor expects (read its JSON schema before calling).

**Description-fallback mode** — for the same story when no Cucumber field is exposed:

```json
{
  "cloudId": "<from phase 0>",
  "projectKey": "ABC",
  "issueTypeName": "Test",
  "summary": "[ABC-456] Content manager publishes a draft directly",
  "additionalFields": {
    "description": "**Gherkin scenario** (no XRay Cucumber field on this instance — Gherkin lives here)\n\n```gherkin\n@DIM-1 @story:ABC-456\nScenario: Content manager publishes a draft directly\n  Given I am signed in as a content manager\n  And I have a draft article titled \"Q4 launch\"\n  When I click \"Publish\"\n  Then the article is visible on the public homepage\n  And the article's status is \"Published\"\n```"
  },
  "labels": ["split-poker-1", "gherkin"]
}
```

Then link (both modes):

```json
{
  "cloudId": "<from phase 0>",
  "type": "Test",
  "inwardIssueKey": "ABC-456",
  "outwardIssueKey": "<key returned by createJiraIssue>"
}
```

Direction follows `getIssueLinkTypes`: outward `tests`, inward `is tested by` — so the **Test issue** is the *outward* side and the **story** is the *inward* side, i.e. `outwardIssueKey = <new Test key>`, `inwardIssueKey = <leaf story key>`. Verify with `getIssueLinkTypes` first because some instances rename the link.

## Quality checks before persisting

For every drafted Scenario, verify:

- [ ] Title describes a behavior, not a test action.
- [ ] Given / When / Then ordering is respected. No When before Given. No Then before When.
- [ ] No implementation details leaking into steps (no SQL, no internal class names, no HTTP codes unless contractually visible).
- [ ] Scenario passes the **independence** check: starting from a fresh state, only the steps in `Background` + this Scenario are required to reach the assertions.
- [ ] Tags are applied (`@DIM-N`, `@story:<KEY>`).

If a Scenario fails any check, fix it in `tree.md` *before* phase 9.
