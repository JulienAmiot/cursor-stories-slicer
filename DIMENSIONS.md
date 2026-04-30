# Split Poker Dimensions

The 16 slicing dimensions used during the vote. **#1–#12** come from Olivier Le Lan's *Split Poker* deck — original article: <https://www.neosoft.fr/nos-publications/blog-tech/split-poker/>. **#13–#16** are local extensions — specialised cousins of generic Le Lan cards that score their own slot because they're the dominant axes for specific kinds of product:

- **#13 Region/Country Variations** and **#14 Language Variations** are sharper cuts of #5 *Data Variations* for global / multi-locale products.
- **#15 Data Source Variations** and **#16 Activation Target Variations** are sharper cuts of #5 / #6 / #11 for **data platform** products — where ingesting from upstream systems and publishing to downstream consumers are usually the loudest slicing axes. Pick these whenever the story is about moving data across system boundaries.

In practice, asking the team about these directly as separate cards produces sharper answers than folding them into the generic Le Lan cards.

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
| 13 | Region / Country Variations | …rolls out across multiple regions or countries with regulatory, tax, payment, or operational differences |
| 14 | Language Variations | …needs to ship in multiple languages where translation, RTL, or plural rules dominate the cost |
| 15 | Data Source Variations | …ingests data from multiple upstream systems with different connection / schema / cadence models |
| 16 | Activation Target Variations | …publishes data to multiple downstream consumers with different delivery / SLA / governance models |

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

## #13 — Region / Country Variations *(local extension)*

**Vote when**: the story rolls out across multiple regions or countries and those regions differ on something *real* — regulations, tax, data residency, payment methods, currency, holidays, support hours, language(s) bundled in. Pick this card when *rollout sequencing across regions* is the dominant slicing question.

**Example**: *As a marketer, I can run a launch campaign across our markets so each region sees the right offer and the right legal disclaimers.*

**Slicing questions**:
- Can you split the story to ship in one region first and enhance with the others later?
- Which region has the simplest regulatory / locale footprint — ship that one first and use it to learn? Or: which region carries the most domain-specific complexity (tax, data residency, payment methods) and should be deferred until the simpler regions have shipped?

**Typical children**:
- "…in the **US** only (single currency, single language, simple tax rules)."
- "…in **EMEA** (multi-currency, GDPR data residency, VAT rules, ~24 languages)."
- "…in **France** specifically (CNIL data residency, French-only UI, French tax)."
- "…in **APAC** (multi-currency, RTL not needed, region-specific payment methods like Alipay)."
- "…in **LATAM** (Spanish + Portuguese, region-specific payment methods like Pix, Boleto)."

**Agent notes**:
- This card overlaps with **#5 Data Variations**. Pick **#13** when *rollout sequencing across regions* is what makes the story large (regulatory / launch-by-launch concerns dominate). Pick **#5** when the data shape itself varies (e.g. address format, currency, units) but the rollout is uniform.
- This card also overlaps with **#14 Language Variations**. Pick **#13** when language is just one of several locale concerns (regulation + currency + language bundle together). Pick **#14** when translation / i18n is the *only* axis that changes.

---

## #14 — Language Variations *(local extension)*

**Vote when**: the story needs to ship in multiple languages and the dominant cost is **localisation** — translation strings, RTL layout, plural rules, date/number formats — *not* the rules or data shape themselves. Pick this card when *which language ships first* is the dominant slicing question.

**Example**: *As a customer, I can browse the product catalogue in my preferred language so the description and reviews are intelligible to me.*

**Slicing questions**:
- Can you split the story to ship in one language first and add the others later?
- Or: which language unlocks the most users — ship that one first and enhance with the rest? Or: which language carries the most i18n surprises (RTL, plural-rules, glyph-extending fonts) and should be deferred until the easier languages have proven the architecture?

**Typical children**:
- "…in **English** (LTR, default plural rules, minimal hardening)."
- "…in **French** (LTR, French-specific plural rules: zero/one/other; accented characters)."
- "…in **Japanese** (LTR, no plurals, glyph-heavy fonts, vertical-writing optional)."
- "…in **Arabic** (RTL, complex plural rules: zero/one/two/few/many/other, mirrored UI)."
- "…in **German** (LTR, long compound words — UI must accommodate ~30 % string growth)."

**Agent notes**:
- This card overlaps with **#5 Data Variations**. Pick **#14** when only the *strings* change. Pick **#5** when the data structure itself varies (e.g. CJK addresses, different name field counts, currency formats).
- This card overlaps with **#13 Region/Country Variations**. Pick **#14** when language is the only locale concern (no regulatory / payment / tax differences). Pick **#13** when language travels in a bundle with region-specific concerns.
- The first language ships the i18n architecture itself (extraction pipeline, translation memory, locale resolver, RTL primitives). Subsequent languages should be cheap by design — if a candidate child for "second language" still costs as much as the first, the architecture wasn't right and the team should re-vote.

---

## #15 — Data Source Variations *(local extension — Data Platform)*

**Vote when**: the story ingests data from multiple upstream systems, and each system carries its own connection model — auth scheme, transport (REST / SFTP / CDC stream / webhook), schema, refresh cadence, rate-limits, ownership. Pick this card when *which source ships first* is the dominant slicing question.

**Example**: *As a data analyst, I want a unified customer view that merges data from CRM, ERP, and product-analytics so I can answer revenue questions without joining three systems by hand.*

**Slicing questions**:
- Can you split the story to ingest from one source first and add the others later?
- Which source has the simplest connection model (e.g. file drop, public API) — ship that one first to validate the pipeline architecture? Or: which source is the most operationally critical and should be deferred until the architecture is hardened?

**Typical children** *(generic)*:
- "…from **Salesforce CRM** (REST API + OAuth2, daily refresh)."
- "…from **SAP ERP** (IDoc / batch SFTP, hourly file drop)."
- "…from **Postgres replica** (CDC stream via Debezium / Kafka, near-real-time)."
- "…from **third-party REST API** (rate-limited, public token auth)."
- "…from **manual CSV upload** (one-off historical backfill)."

**Typical children** *(pharma / health-data platform)*:
- "…from **Veeva CRM** (OneKey HCP master data, REST API)."
- "…from **IQVIA Xponent** (sales-rep performance, file drop)."
- "…from **Komodo / Symphony** (US prescription claims, partner SFTP)."
- "…from **Marketing Cloud / Eloqua** (engagement events, webhook)."
- "…from **internal master data hub** (REST API, OneSecurity)."

**Agent notes**:
- Overlaps with **#5 Data Variations**. Pick **#15** when the *connection model* is what makes the story large (auth / transport / refresh cadence dominates). Pick **#5** when the data *shape* varies but the connection is uniform.
- Overlaps with **#11 Platform Variations**. Pick **#15** when the platform sits *upstream* of your system (you ingest *from* it). Pick **#11** when the platform is *the user's runtime* (web / mobile / kiosk).
- The first source ships the ingestion architecture (extractor, schema registry, error queue, monitoring, replay). Subsequent sources should mostly be configuration — if a candidate child for "second source" still costs as much as the first, the architecture wasn't right and the team should re-vote.

---

## #16 — Activation Target Variations *(local extension — Data Platform)*

**Vote when**: the story exposes transformed data to multiple downstream consumers, and each target carries its own delivery model — push vs pull, schema, freshness SLA, authorization, governance, audit requirements. Pick this card when *which consumer ships first* is the dominant slicing question. This is the mirror image of #15.

**Example**: *As a marketing operations lead, I want our customer-360 attributes activated in our marketing platforms so campaigns can target by engagement score and last-purchase date without me exporting CSVs.*

**Slicing questions**:
- Can you split the story to activate to one target first and add the others later?
- Which target has the simplest delivery model (e.g. read from the warehouse) — ship that one first to validate the data product? Or: which target carries the strictest SLA / governance and should be deferred until the data product is proven on simpler consumers?

**Typical children** *(generic)*:
- "…into **Snowflake / BigQuery** (warehouse table, daily refresh — BI consumers read from here)."
- "…into **Tableau / Power BI** (dashboard refresh, warehouse-backed)."
- "…into **Salesforce CRM** (reverse-ETL via Hightouch / Census, daily upsert)."
- "…into **Marketing Cloud / Marketo** (audience push, daily)."
- "…into **internal feature store** (model training, hourly batch)."
- "…into **streaming topic** (real-time Kafka, downstream microservices)."
- "…via **CSV export** (manual / SFTP for partner)."

**Typical children** *(pharma / health-data platform)*:
- "…into **Veeva CRM** (HCP segment / next-best-action, daily reverse-ETL)."
- "…into **Marketing Cloud** (HCP engagement audiences, weekly push)."
- "…into **Power BI / Tableau** (HCP-360 dashboard for field reps)."
- "…into **internal feature store** (HCP propensity model, batch retraining)."
- "…into **partner SFTP** (regulatory / compliance reporting)."
- "…into **internal microservice API** (next-best-action service for the HCP portal)."

**Agent notes**:
- Mirror of **#15** — same shape, opposite direction. Use **#15** for *ingest* slicing, **#16** for *activation* slicing. When a story does both ingest *and* activation, the team should usually slice by source first (closer to the data) and treat targets as a follow-up Epic.
- Overlaps with **#6 Interface Variations**. Pick **#16** when the *downstream system* is the natural slicing axis (each consumer has its own delivery model and SLA). Pick **#6** when the user-facing UI is what varies (web vs mobile vs CLI of the *same* system).
- Overlaps with **#11 Platform Variations**. Pick **#16** when the platform sits *downstream* of your system. Pick **#11** when the platform is *the user's runtime*.
- The first activation ships the architecture (reverse-ETL adapter or push connector, schema mapping, error / replay queue, audit log). Subsequent targets should mostly be configuration — if a candidate child for "second target" still costs as much as the first, the architecture wasn't right and the team should re-vote.

---

## Notes for the agent

- When applying a dimension, **start from its slicing question**, not from your own decomposition instinct. The question is the prompt that produces good slices.
- The "Typical children" lists are illustrative, not templates — never copy them verbatim. Generate slices from the actual story's domain.
- If two dimensions could equally apply, prefer the one that produces children that are individually valuable and orderable — i.e. you could ship #1, learn, and decide if you still need #2.
