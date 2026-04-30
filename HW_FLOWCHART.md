# Humanizing Work — Story Splitting Flowchart

A textual rendering of Richard Lawrence's *How To Split A User Story* flowchart (© 2011–2020 Humanizing Work, last updated 2020-10-01). Original guide and PDF: <https://www.humanizingwork.com/the-humanizing-work-guide-to-splitting-user-stories/>. The PDF itself is not redistributed in this repo — fetch it from the upstream URL when the team wants the visual.

This is the **fallback** dimension catalogue and — more importantly — the **"is the story small enough?" gate** used between phases 4, 5, 6 of the Split Poker session.

## Use cases for this file

1. **INVEST gate** — before slicing, after every level, ask: "Does each story satisfy INVEST (except possibly Small)?". This is the entry & exit criterion of the flowchart.
2. **Last-resort dimension** — if Split Poker voting produces an unworkable winner, fall back to the patterns below in the order printed (they're roughly ordered by frequency of usefulness).
3. **Spike trigger** — when no pattern produces good slices, recommend a Spike Break (Split Poker #12).

## INVEST recap

A good story is:

- **I**ndependent — minimal dependencies on other stories.
- **N**egotiable — not a pre-baked contract.
- **V**aluable — delivers user or business value on its own.
- **E**stimable — the team can size it.
- **S**mall — fits in a sprint, ideally a few days.
- **T**estable — has a clear pass/fail definition.

A story entering the slicing process should satisfy INVEST except possibly **S**mall. After slicing, every leaf should satisfy *all* of INVEST.

## The 1-2-3 process

1. **Prepare the input story.**
   - Does the big story satisfy INVEST except, perhaps, Small?
   - **No** → combine it with another story or reformulate it to get a good (if large) starting story.
   - **Yes** → proceed to step 2.

2. **Apply the splitting patterns.** Walk down the patterns in order. For each: ask the *trigger question*; if **yes**, ask the *split question* and try to produce children. If you produce viable children, run them through step 3. If not, try the next pattern.

3. **Evaluate the split.**
   - Are the new stories roughly equal in size? If grossly unequal: try another pattern.
   - Is each story about the same as the others in *kind* of work? If yes, you may have waste in each — try another pattern.
   - Is there an obvious story to start with that gets you early value, learning, or risk mitigation? If yes — **you're done** (though you could try another pattern to see if it works better).
   - If no, can you deprioritize or delete some of them? If yes, **you're done**. If still no, try another pattern.
   - Do each of the resulting stories satisfy INVEST? If yes, **you're done**. If not, recurse on the offending child.

## Splitting patterns (in order)

These mirror Split Poker's catalogue but are listed in the HW recommended order. Use the same trigger / split structure when applying them.

### 1. Workflow Steps
- **Trigger**: Does the story describe a workflow?
- **Split**: Can you split so you do the beginning and end first and enhance with stories from the middle? Or: take a thin slice through the workflow and enhance it later.

### 2. Business Rule Variations
- **Trigger**: Does the story have a variety of business rules?
- **Split**: Can you do a subset of the rules first and enhance with additional rules later?

### 3. Variations in Data
- **Trigger**: Does the story do the same thing on different kinds of data?
- **Split**: Can you process one kind of data first and enhance with the other kinds later?

### 4. Interface Variations
- **Trigger A**: Does the story have a complex interface?
  - **Split**: Is there a simple version of the interface you could do first?
- **Trigger B**: Does the story get the same kind of data via multiple interfaces?
  - **Split**: Can you handle data from one interface first and enhance with the others later?

### 5. Major Effort
- **Trigger**: When you apply the obvious split, is whichever story you do first the most difficult?
- **Split**: Could you group the later (cheap) stories and defer the decision about which one comes first?

### 6. Simple/Complex
- **Trigger**: Does the story have a simple core that provides most of the value and/or learning?
- **Split**: Could you split the story to do that simple core and enhance it with later stories?

### 7. Defer Performance
- **Trigger**: Does the story get much of its complexity from satisfying non-functional requirements like performance?
- **Split**: Could you split the story to just make it work first, then enhance it to satisfy the non-functional requirement?

### 8. Operations
- **Trigger**: Does the story include multiple operations? (e.g. "manage" or "configure" something)
- **Split**: Can you split the operations into separate stories?

### Last resort — Break out a Spike
- **Trigger**: Does the story have many unknowns?
- **Split**: Can you define the 1–3 questions most holding you back? Take a break, write a spike with those questions, do the minimum to answer them, and start again at the top of this process.

## Decision-tree summary

```
START
  ↓
Does input satisfy INVEST (except Small)?  ── No ─→ Combine / reformulate ─→ START
  ↓ Yes
Walk patterns 1-8 in order:
  → Trigger matches? ── No ─→ next pattern
                       │
                       Yes
                       ↓
                    Apply split → produce children
                       ↓
                    Evaluate:
                      • Roughly equal in size?           ── No ─→ try another pattern
                      • Same kind of work in each?       ── Yes ─→ try another pattern (likely waste)
                      • Obvious starter for value/learn? ── Yes ─→ DONE
                      • Can deprioritize / delete some?  ── Yes ─→ DONE
                      • Each child satisfies INVEST?     ── No ──→ recurse on offender
                                                         ── Yes ─→ DONE

If no pattern works → break out a Spike (last resort), answer the unknowns, restart.
```

## How the Split Poker session uses this file

- After phase 4, 5, 6 — for each candidate child, run the **Evaluate the split** checks above. If a check fails, ask the team to refine before locking the level.
- During phases 5 and 6 — if a child is already INVEST-small per the gate, mark it `[leaf]` and skip further slicing on that branch.
- If voters lean toward a dimension that doesn't apply (the trigger question yields a clear "no"), gently surface the mismatch and offer the next-best vote.
