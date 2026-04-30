# Split Poker Dimensions

The 12 slicing dimensions used during the vote. Source: Olivier Le Lan's *Split Poker* deck (cards reproduced in `../../../split-poker-olivier-le-lan/examples/`).

Each card has two faces:

- **Voting face** — what the dimension *is*, with an example user story so voters can recognize when it applies.
- **Slicing face** — the question to ask once the dimension wins. The agent uses this question verbatim to generate candidate child stories.

Use the compact summary below when presenting the deck during the vote. Use the full per-card sections when slicing.

## Compact deck (for the vote)

| # | Dimension | Vote when the story… |
|---|---|---|
| 1 | Workflow Steps | …describes a multi-step workflow |
| 2 | Business Rule Variations | …has several business-rule variants |
| 3 | Major Effort | …has one obvious sub-piece much harder than the rest |
| 4 | Simple / Complex | …has a simple core surrounded by complex extensions |
| 5 | Data Variations | …does the same thing on different kinds of data |
| 6 | Interface Variations | …has a complex UI, or one process behind multiple UIs |
| 7 | Defer Performance | …gets its complexity from non-functional requirements (perf, latency, scale) |
| 8 | Operations (CRUD) | …bundles multiple operations (manage / configure something) |
| 9 | User Roles | …serves several user roles |
| 10 | Happy / Unhappy | …has rich error / unhappy paths |
| 11 | Platform Variations | …does the same thing on multiple platforms / devices |
| 12 | Spike Break | …has too many unknowns to slice yet |

---

## #1 — Workflow Steps

**Vote when**: the story describes a workflow with distinct steps.

**Example**: *As a content manager, I can publish a news story to the corporate website.*

**Slicing question** (use to generate children):
- Can you split the story so you do the beginning and end of the workflow first and enhance with stories from the middle?
- Or: can you take a thin slice through the workflow first and enhance it with more stories later?

**Typical children**:
- "…I can publish a news story directly to the corporate website."
- "…I can publish a news story with editor review."
- "…I can publish a news story with legal review."

---

## #2 — Business Rule Variations

**Vote when**: the story has a variety of business rules (date ranges, eligibility, pricing tiers, …).

**Example**: *As a traveller, I can search for flights with flexible dates.*

**Slicing question**:
- Can you split the story so you do a subset of the rules first and enhance with additional rules later?

**Typical children**:
- "…as 'n days between x and y'."
- "…as 'a weekend in December'."
- "…as '± n days'."
- "…of x and y."

---

## #3 — Major Effort

**Vote when**: applying the obvious split, one of the resulting stories is dramatically harder than the others. Do that one alone first.

**Example**: *As a client, I can pay for my flight with VISA, MasterCard, Diners Club, or Amex.*

**Slicing question**:
- Could you group the later (cheap) stories and defer the decision about which one comes first, and ship the hard one as its own story?

**Typical children**:
- "…I can pay with one credit card type (VISA, MC, DC, or AMEX)."
- "…I can pay with all four credit card types (VISA, MC, DC, AMEX)."

---

## #4 — Simple / Complex

**Vote when**: the story has a simple core that delivers most of the value or learning, surrounded by less critical complexity.

**Example**: *As a traveller, I can search for flights between two destinations.*

**Slicing question**:
- Could you split the story to do that simple core first and enhance with later stories?

**Typical children**:
- "…specifying a max number of stops."
- "…including nearby airports."
- "…using flexible dates."

---

## #5 — Data Variations

**Vote when**: the story does the same thing on different kinds of data (locales, currencies, content types, …).

**Example**: *As a content manager, I can create news stories.*

**Slicing question**:
- Can you split the story to process one kind of data first and enhance with the other kinds later?

**Typical children**:
- "…in English."
- "…in Japanese."
- "…in Arabic."

---

## #6 — Interface Variations

**Vote when**: the story has a complex interface, **or** the same data flows through multiple interfaces. There are two sub-variants — pick the one that fits.

**Example**: *As a user, I can search for flights between two destinations.*

**Slicing question (interface complexity)**:
- Is there a simple version of the interface you could do first?

**Slicing question (multiple interfaces)**:
- Can you split the story to handle data from one interface first, then enhance with the others later?

**Typical children**:
- "…using simple date input."
- "…with a fancy calendar UI."

---

## #7 — Defer Performance

**Vote when**: most of the story's complexity comes from non-functional requirements (latency, throughput, memory, scale).

**Example**: *As a user, I can search for flights between two destinations.*

**Slicing question**:
- Can you split the story to just make it work first, then enhance it to satisfy the non-functional requirement?

**Typical children**:
- "…(slow) just get it done, show a 'searching' animation."
- "…in under 5 seconds."

---

## #8 — Operations (CRUD)

**Vote when**: the story bundles multiple operations — typically a "manage" or "configure" verb hides Create / Read / Update / Delete.

**Example**: *As a member, I can manage my account.*

**Slicing question**:
- Can you split the operations into separate stories?

**Typical children**:
- "…I can sign up for an account."
- "…I can edit my account settings."
- "…I can cancel my account."

---

## #9 — User Roles

**Vote when**: the story serves several roles, each with different needs.

**Example**: *As a news organization I want to publish new articles on our homepage so customers have a reason to return periodically.*

**Slicing question**:
- Can you split the story to handle one role at a time?

**Typical children**:
- "As a customer I want to read a new article…"
- "As a journalist I want to write an article…"
- "As an editor I want to review the article before publishing…"

---

## #10 — Happy / Unhappy

**Vote when**: the story has meaningful unhappy paths (validation errors, retries, account lockouts, fallback flows).

**Example**: *As a customer I want to log in with my account so that I can access secured pages.*

**Slicing question**:
- Can you split the story to handle the happy use case first, then enhance with unhappy-scenario stories?

**Typical children**:
- "…so that I can access secure pages (happy)."
- "…I want to be able to reset my password so I can try to log in again (unhappy)."
- "As site owner I want to block users that log in incorrectly three times in a row, so I can protect the site against hackers (unhappy)."

---

## #11 — Platform Variations

**Vote when**: the story does the same thing on multiple platforms or devices (web, mobile, tablet, kiosk, print…).

**Example**: *As team member I want to view the Scrum Board, so I know the status of the sprint.*

**Slicing question**:
- Can you split the story to handle one platform at a time?

**Typical children**:
- "…on my desktop."
- "…on my mobile phone."
- "…on a touchscreen."
- "…on a printout."

---

## #12 — Spike Break

**Vote when**: the team can't slice the story because there are too many unknowns. This dimension does **not** produce shippable children — it produces a research spike.

**Example**: *As a user, I can pay by credit card.*

**Slicing question**:
- Can you define the 1–3 questions most holding you back?

**Typical children**:
- "Investigate credit card processing."
- "Implement credit card processing (as one or more stories) — created after the spike."

When #12 wins, slicing pauses: schedule the spike, then re-run this skill on the original item once the unknowns are answered.

---

## Notes for the agent

- When applying a dimension, **start from its slicing question**, not from your own decomposition instinct. The question is the prompt that produces good slices.
- The "Typical children" lists are illustrative, not templates — never copy them verbatim. Generate slices from the actual story's domain.
- If two dimensions could equally apply, prefer the one that produces children that are individually valuable and orderable — i.e. you could ship #1, learn, and decide if you still need #2.
