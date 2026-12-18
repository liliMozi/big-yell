---
name: big-yell
description: Turns a bold ask like "make this 100x faster" or "halve this codebase" into a goal an agent can actually reach. Use when the user wants a big measurable jump in speed, memory, size, cost or reliability, or gives a vague "make it much better". Finds the physical floor, sizes the goal by the gap, names the expert methods, locks a barrier of tests and paired goals, then measures and retries.
---

# Big Yell

The Big Yell Theory: a big, loud goal ("100x faster!") pushes an agent past small patches toward structural change. A yell alone thrashes. This skill puts a floor under the yell, a map in front of it and a barrier around it, so the goal is somewhere the agent can arrive.

Run the five stages in order. Fill in the flight plan at the end before changing any code. Skip this skill for bug fixes and small edits with no number to move.

## 1. Floor

Find how far the current number is from the best that is possible at all.

- **Measure now.** One metric, one unit, one repeatable command. No number, no yell.
- **Find the floor**, the value no cleverness can beat. Three ways, strongest first:
  - by physics: light in fibre, disk and memory bandwidth, what the hardware can do
  - by counting: the work that cannot be skipped (every byte read once, every item touched once)
  - by measurement: time the bare work alone (only read the file, only make the call)
- **Gap = now ÷ floor.** Write the floor's assumptions next to it.
- **Read the gap.** 100 or more: 100x is on the table. Around 10: aim to close most of it. Under about 1.5: you are at the floor. Stop tuning and say so. The only moves left change the problem: do less work, do it closer, do it less often.

This is the "idiot index" (what a thing costs over what its raw materials cost) applied to code: what the code costs over what physics charges.

## 2. Delusional goal

- Set one headline number sized by the gap, with its unit and the command that measures it: "from 40 s to under 1 s".
- It should feel a little delusional. If tuning what exists could reach it, it is too small. The goal has to force a different approach.
- A user's "100x" stands when the gap allows it. When it doesn't, give the largest honest number and show the floor that caps it.

## 3. Map

Get the field's own words before choosing a route.

- **With Pathfinder installed:** name the field, read its file (three at most), take the key ideas, named methods and classic traps.
- **Without it:** write down the field's five to eight standard terms yourself: where the cost comes from, the named methods that cut it, the traps.
- Find where the cost is before touching it. For speed that means profiling to find the hot path.
- List two to four routes in those terms, each with the share of the gap it could close. Take the biggest first.

## 4. Barrier

Lock this before the first change. The barrier never moves to let the goal through.

- **Green before.** Run the existing tests on the untouched code. If there are none, write tests that pin current behaviour.
- **Targeted end-to-end test.** Not a generic one. For the chosen route, ask: if this change goes wrong, where exactly does it break? Write the end-to-end test that goes to those corners. It must pass on the old code first, then on the new.
- **Paired goals.** The headline never travels alone. Pair it with every number it could quietly wreck, each with a line it may not cross: memory, behaviour (same outputs), safety (no check, validation or error path removed). The pairs can be bold too: 100x faster, and less memory, and no behaviour change, and safer. One number chased alone wrecks the rest (Goodhart's law).
- Never delete, skip or loosen a test, change the benchmark, or special-case the benchmark's input to reach the goal.

| Route | Corners where it breaks |
|---|---|
| Caching, memoization | stale data after an update, invalidation, colliding keys, cold start |
| Parallel, async | ordering, races, shared state, partial failure |
| Batching | empty batch, batch of one, last partial batch, one bad item |
| New algorithm or data structure | empty and huge inputs, duplicates and ties, result order, number precision |
| Lazy, streaming | reading twice, early exit, resources left open |
| Deleting code | callers outside the repo, config and reflection, rare paths, error handling |

## 5. Measure and retry

- Measure with the same command on the same machine, several runs. Report the median and the spread.
- Short of the goal? Hold a mini-retro: what stopped it (measure where the remaining cost is), which assumption was wrong, which route on the map is next. Take a different route, not a tweak of the same one, and go again.
- Stop when the goal is hit, when the number is within about 1.5x of the floor, or when three rounds add nothing. If the barrier cannot hold, revert the change.
- Report before, after, floor, every paired goal, and what blocks the rest. A shortfall told plainly beats a win that moved the barrier.

## Flight plan

```
Metric:   <what, unit, command>
Now:      <number>
Floor:    <number> (<physics | counting | measured>; assumes ...)
Gap:      <now ÷ floor>
Goal:     <headline number>
Pairs:    <memory ≤ ...> · <behaviour: ...> · <safety: ...>
Map:      <field> → <route 1 (share of gap)>, <route 2>, ...
Barrier:  <tests green before> · <targeted end-to-end: corners ...>
```

Worked examples, starting with a ping checked against the speed of light: `examples.md`.
