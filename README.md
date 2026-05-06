# stories-slicer (Cursor skill)

A **Cursor Agent Skill** that turns the chat into a Split Poker facilitator. It pulls any Jira item (Phase, Feature, Epic, Story, Task, Bug, …) plus its linked Confluence pages and attachments, runs a multi-voter dimension vote, then runs up to **`MAX_DIMENSIONS`** rounds (default 3) — round R asks the team for the **values** of the R-th-place dimension, with a continue/stop gate after each round. The final stories are the **Cartesian product** of the chosen value sets — e.g. roles `{a, b, c}` × steps `{d, e}` × rules `{f, g, h, i}` = 24 leaves named `9a1d2f`, `9a1d2g`, …, `9c1e2i`. Each leaf gets a coherent summary, a functional scenario (Gherkin), and an issue-type suggestion before anything is created. Persistence is hierarchy-aware: Phase/Feature → Epic, Epic → Story / Dev Task / Task / Bug, level-0 → siblings of the source under the same parent. Gherkin lands as XRay Test issues if XRay is fully installed, otherwise inside the leaf's Acceptance Criteria field. Nothing hits Jira until you say "yes, create".

## Activate it

In any Cursor session in this repo, just say:

> "Let's slice HOV-3670 with the team — Alice, Bob, Carol, Dan."

…or *"split poker on this epic"*, *"decompose this feature into Epics"*, *"break this Story into siblings under the same parent"*, etc. The agent reads `SKILL.md` and starts the session.

## How a session flows

The 9-phase workflow defined in `SKILL.md`. Voting and value-elicitation happen one round at a time, with an explicit continue/stop gate between rounds. Nothing hits Jira until phase 9.

```mermaid
flowchart TD
  Start(["Operator: 'slice ISSUE-KEY with the team'"]) --> P0["Phase 0 — Pre-flight<br/>Discover user-atlassian MCP<br/>Load DIMENSIONS, HW_FLOWCHART, BDD_TEMPLATES"]
  P0 --> P1["Phase 1 — Select project and item<br/>Ingest linked Confluence + attachments<br/>Classify hierarchy level"]
  P1 --> P2["Phase 2 — Roster of voters<br/>active vs passive roles"]
  P2 --> P3["Phase 3 — Vote on dimensions<br/>top MAX_DIMENSIONS win (default 3)"]
  P3 --> P4["Phase 4 — Round 1<br/>values of dimension #1"]
  P4 --> G4{"Continue?"}
  G4 -- stop --> P7
  G4 -- continue --> P5["Phase 5 — Round 2<br/>values of dimension #2"]
  P5 --> G5{"Continue?"}
  G5 -- stop --> P7
  G5 -- continue --> P6["Phase 6 — Round 3<br/>values of dimension #3<br/>last allowed round"]
  P6 --> P7["Phase 7 — Build leaves<br/>Cartesian product of value sets<br/>summary + Gherkin + issue-type per leaf"]
  P7 --> P8["Phase 8 — Save draft<br/>slicing-sessions/DATE-KEY/tree.md + tree.json"]
  P8 --> P9{"Phase 9<br/>Operator says 'yes, create'?"}
  P9 -- no --> Stop(["Stop — nothing written to Jira"])
  P9 -- yes --> Persist["Persist hierarchy-aware<br/>+ slice links from source<br/>+ handle source (same-level mode)<br/>+ XRay Tests if XRay installed"]
  Persist --> Done(["Done — N leaves in Jira"])
```

## Worked example — slicing a data-platform epic

A fictitious worked example. The source is intentionally vague — the kind of headline a PM writes before any slicing happens — and the team votes in three dimensions taken from `DIMENSIONS.md`.

**Source**: `CDP-42 — Onboard customer events to the analytics platform`

| Round | Dimension (`DIMENSIONS.md`) | Values | Letter code |
|---|---|---|---|
| 1 | #15 Data Source | Salesforce CRM / Mobile App | `1S` / `1M` |
| 2 | #13 Region / Country | EU / US | `2E` / `2U` |
| 3 | #16 Activation Target | Snowflake (warehouse) / Braze (reverse-ETL) | `3S` / `3B` |

The Cartesian product gives **2 × 2 × 2 = 8 leaves**. The mindmap below uses six levels: `epic → source → region → target → story title → scenario`. Each story title carries the value of every dimension on its path (the verb shifts with the target — *Land …* for warehouse, *Activate …* for reverse-ETL). Each story has a **Passing** scenario and, when a meaningful negative path exists, a **Failing** scenario as a sibling. Two of the eight leaves intentionally have no Failing — their happy-path acceptance is enough at this granularity, and the failure modes belong to cross-cutting concerns (rate limiting, generic data-quality) that don't deserve a leaf-level test.

```mermaid
mindmap
  root(("CDP-42<br/>Onboard customer events<br/>to the analytics platform"))
    Salesforce CRM
      EU
        Snowflake
          ["<b>1S2E3S — Land Salesforce·EU contact updates into Snowflake</b>"]
            ["<b>Passing</b><br/>Given an EU Salesforce contact's email field is updated<br/>When the CDC connector polls the Salesforce change feed<br/>Then a new row appears in SNOWFLAKE.RAW_EU.SALESFORCE_CONTACT within 5 minutes<br/>And the row carries data_residency = EU and source_org = SF_EU"]
            ["<b>Failing</b><br/>Given an EU Salesforce contact's email field is updated<br/>When the pipeline is misconfigured to target a US-region Snowflake account<br/>Then the load is aborted with error data_residency_policy_violation<br/>And the change is parked in the EU dead-letter topic for replay"]
        Braze
          ["<b>1S2E3B — Activate Salesforce·EU contact updates to Braze</b>"]
            ["<b>Passing</b><br/>Given an EU Salesforce contact has marketing_consent = true<br/>When the contact's email is updated and the reverse-ETL sync runs<br/>Then the contact is upserted to the Braze EU workspace within 10 minutes<br/>And the email_subscribe attribute is set to subscribed"]
            ["<b>Failing</b><br/>Given an EU Salesforce contact has marketing_consent = false<br/>When the reverse-ETL sync runs for that contact<br/>Then no Braze API call is issued for that contact<br/>And an audit row is written with reason = skipped_missing_consent"]
      US
        Snowflake
          ["<b>1S2U3S — Land Salesforce·US contact updates into Snowflake</b>"]
            ["<b>Passing</b><br/>Given a US Salesforce contact's phone field is updated<br/>When the CDC connector polls the Salesforce change feed<br/>Then a new row appears in SNOWFLAKE.RAW_US.SALESFORCE_CONTACT within 5 minutes<br/>And the row carries data_residency = US and source_org = SF_US"]
            ["<b>Failing</b><br/>Given a new custom field is added to the US Salesforce Contact object<br/>When the next CDC batch carries that previously-unknown field<br/>Then the load is paused before any row is committed<br/>And a schema-evolution Jira issue is auto-filed against the data team"]
        Braze
          ["<b>1S2U3B — Activate Salesforce·US contact updates to Braze</b>"]
            ["<b>Passing</b><br/>Given a US Salesforce contact's lifecycle_stage changes to customer<br/>When the reverse-ETL sync runs for that contact<br/>Then the contact is upserted to the Braze US workspace within 10 minutes<br/>And the custom attribute lifecycle_stage equals customer"]
    Mobile App
      EU
        Snowflake
          ["<b>1M2E3S — Land EU Mobile App events into Snowflake</b>"]
            ["<b>Passing</b><br/>Given the EU Mobile App SDK emits a screen_view event for a logged-in user<br/>When the streaming ingester batches the event<br/>Then a row appears in SNOWFLAKE.RAW_EU.MOBILE_EVENTS within 1 minute<br/>And the row is partitioned on event_date and tagged data_residency = EU"]
            ["<b>Failing</b><br/>Given a screen_view event arrives with user_id missing<br/>When the ingester validates the payload<br/>Then the row lands in SNOWFLAKE.RAW_EU.MOBILE_EVENTS_QUARANTINE<br/>And the row carries reason = missing_identifier"]
        Braze
          ["<b>1M2E3B — Activate EU Mobile App events to Braze</b>"]
            ["<b>Passing</b><br/>Given an EU Mobile App user with tracking_consent = true completes a purchase<br/>When the streaming activation pipeline forwards the event<br/>Then Braze EU records a custom event purchase_completed for that user<br/>And the revenue attribute equals the order total in EUR"]
            ["<b>Failing</b><br/>Given an EU Mobile App user has revoked tracking_consent<br/>When that user triggers a purchase_completed event in the app<br/>Then the SDK does not transmit the event downstream<br/>And no Braze API call is made for that user"]
      US
        Snowflake
          ["<b>1M2U3S — Land US Mobile App events into Snowflake</b>"]
            ["<b>Passing</b><br/>Given the US Mobile App SDK emits a session_start event<br/>When the streaming ingester batches the event<br/>Then a row appears in SNOWFLAKE.RAW_US.MOBILE_EVENTS within 1 minute<br/>And the row is partitioned on event_date and tagged data_residency = US"]
        Braze
          ["<b>1M2U3B — Activate US Mobile App events to Braze</b>"]
            ["<b>Passing</b><br/>Given a known US Mobile App user starts a session<br/>When the streaming activation pipeline forwards the event<br/>Then Braze US records a custom event active_user for that user<br/>And the last_seen attribute is updated to the event timestamp"]
            ["<b>Failing</b><br/>Given a US Mobile App session_start event arrives for an anonymous device<br/>When the activation pipeline cannot resolve the device to a Braze external_id<br/>Then the event is buffered for up to 24 hours<br/>And it is replayed once an external_id is aliased to that device"]
```

> Each path **root → story title** is one story; the leaf code (`1<S|M>2<E|U>3<S|B>`) just repeats that path in compact form. Cross-leaf concerns (orchestration, lineage, ownership) belong on the epic, not on individual stories.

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
