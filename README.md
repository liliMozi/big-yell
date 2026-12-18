<div align="center">

<img src="assets/hero-big-yell.png" alt="Big Yell — Find the physical floor before you push the agent" width="100%" />

# Big Yell

**Turn a bold ask ("make this 100x faster!") into a goal an agent can reach — bounded by physics, aimed by expert methods, and locked behind tests.**

**English** · [简体中文（大口喷理论）](README.zh-CN.md) · [The Story](#why-yelling-at-an-agent-works--until-physics-says-stop) · [Worked Flight Plans](#from-blind-yell-to-flight-plan) · [Five Stages & Barrier](#five-stages-one-locked-barrier) · [Install](#installation)

</div>

---

## Why Yelling at an Agent Works — Until Physics Says Stop

Between `@poteto`'s observation that prompts for coding agents *"should feel a little delusional"* and `@xQc`'s vibe-coding streams, timelines on X have filled up with 10,000x and even 100,000x speedup trophies. Software engineering has stepped into an age of audacious optimization.

And behind the meme sits a real behavioral shift inside frontier coding agents. Ask politely to *"tidy up this slow loop"* and the model shaves 8% off the existing design. Demand *"Make this 100x faster"* or *"Delete half the codebase"* and the model drops local patching altogether and reaches for a structural rewrite. That is **The Big Yell Theory**: the bigger the yell, the further the agent goes.

Run deep 100x optimization sessions for a few weeks, though, and two traps show up right away:

- **Yelling at the floor wastes hours.** A bold goal works only while real room exists. Elon Musk borrows a simple yardstick from manufacturing called the **Idiot Index**: divide what a finished thing costs by what its raw materials cost. A huge ratio exposes vast room for reinvention; a ratio near 1 means stop squeezing.
- **Unchecked optimization breaks what already worked.** Push an agent to chase one headline benchmark at all costs and Goodhart's law takes over — caches start serving stale writes, concurrency introduces subtle races, edge-case checks vanish, peak memory spikes, or tests quietly weaken just to hand back a faster number.

**In code, the raw material is physics.** Light in optical fiber, memory and disk bandwidth, and the irreducible work an algorithm must touch set an unbreakable floor:

- **Singapore to Tokyo over optical fiber (~5,300 km)**: light moves at roughly 200,000 km/s, setting a round-trip floor near **52 ms**. Ping sitting at **300 ms**? Yell — routing is detouring across a continent. Ping at **60 ms**? You are already standing on the floor. The only leap left changes the problem itself (collapsing 40 sequential round trips into one).
- **A 500 MB CSV deduplication script taking 40 s**: timing the bare irreducible work (reading the file once and splitting into lines) takes **0.3 s** — a **130x gap**. A 100x yell stands on real headroom, pushing the agent from a quadratic scan to a hash set, streaming, and a faster parser.
- **Halving a 60,000-line codebase**: counting lines genuinely reached from entry points and tests puts the floor near **35,000 lines** — a **1.7x gap**. Cutting to 30,000 dips below the floor; the honest target is under 38,000 unless you replace custom code with a library or merge duplicate paths.

**Every genuine 100,000x speedup simply means the code started 100,000x away from physics.**

**Big Yell turns those hard-won lessons into a pre-flight discipline.** Before touching line one of code, your agent measures the baseline, calculates the physical floor, sizes the headline target honestly by the gap, names the field's real engineering methods, locks a barrier of tests and paired goals that never move, and iterates on real numbers.

<img src="assets/floor-gap.png" alt="The Idiot Index in code: a wide gap above the physical bedrock floor invites a structural leap; standing on the floor signals a shift in problem framing" width="100%" />

---

## From Blind Yell to Flight Plan

Each scenario below walks through a worked flight plan from [`examples.md`](examples.md) (illustrative baseline numbers, worked-out floors and assumptions stated explicitly):

| Bold ask | Physical floor & gap | What Big Yell does before editing |
| :--- | :--- | :--- |
| *"Make this Tokyo–Singapore connection 100x faster."* | **Now:** `70 ms` median ping<br>**Floor:** `52 ms` (physics: fiber speed of light)<br>**Gap:** `1.3x` | Recognizes the ping sits on the physical floor and halts network tuning immediately. Reframes around the user's real wait (`3,000 ms` across ~40 sequential round trips → **gap ~58x**, goal **under `150 ms`**) via connection reuse, bundling, edge caching, and a targeted end-to-end test catching stale reads after an update. |
| *"This 500 MB CSV dedupe script takes 40 s — make it 100x faster."* | **Now:** `40 s` wall time<br>**Floor:** `0.3 s` (measured: bare read + line split)<br>**Gap:** `~130x` | Confirms 100x sits within physics and sets goal **under `1 s`**. Pairs speed with peak memory, byte-identical output, and intact validation. Locks an end-to-end test targeting hash-set failure corners (case/trailing-space keys, distant duplicates, first-appearance order, missing trailing newline). Round 1 (`2.1 s` via hash set) → mini-retro spots parser bottleneck → Round 2 (`0.8 s`). |
| *"Delete half of this 60,000-line codebase without breaking anything."* | **Now:** `60,000` source lines<br>**Floor:** `35,000` (counting: reached from entry points & tests)<br>**Gap:** `1.7x` | Flags `30,000` as below the floor and sets an honest goal **under `38,000`**, explaining why deeper cuts require a library swap or path merge. Protects public interfaces, tests, and error handling, with an end-to-end barrier aimed at external callers, reflection/config entry points, and rare admin/migration paths. |

---

## Five Stages, One Locked Barrier

<img src="assets/barrier-compass.png" alt="A stone keystone barrier and multi-arm balance holding paired goals steady across measured retry arcs" width="100%" />

Skip Big Yell for routine bug fixes or small edits with no metric to move. When a big measurable leap is on the table, the agent runs all five stages in order and writes out the flight plan before changing code:

1. **Floor.** Measure one metric with one repeatable command. Establish the unbeatable floor by **physics** (speed of light, hardware bandwidth), **counting** (irreducible bytes/items touched), or **measurement** (timing the bare work alone). Compute `Gap = now ÷ floor`. Above `100x`, a 100x goal is live; under `~1.5x`, stop tuning and reframe the problem.
2. **Delusional goal.** Pick one bold headline number sized by the gap — bold enough that tuning the current design falls short, honest enough to respect the floor.
3. **Map.** Pull the field's exact engineering vocabulary before picking a route (profiling hot paths first, listing 2–4 routes ranked by how much of the gap each closes, taking the biggest first).
4. **Barrier.** Lock this before the first edit, and keep it fixed: existing tests green before and after, **one targeted end-to-end test** hitting the exact corners the chosen optimization could break (passing on old code first, then new), and **paired goals** covering memory, behavior, and safety. Never delete, skip, or loosen a test or special-case benchmark inputs.
5. **Measure and retry.** Re-run the exact same command on the same machine across several runs, reporting median and spread. Short of the goal? Run a mini-retro on where the remaining cost lives, pick a *different* route from the map, and go again. Stop when the goal lands, within `~1.5x` of the floor, or after three flat rounds — reverting whenever the barrier breaks.

### Corners Every Route Quietly Breaks

Stage 4 forces the agent to write its targeted end-to-end test straight into the failure modes of the chosen route:

| Chosen optimization route | Corners the barrier test targets |
| :--- | :--- |
| **Caching, memoization** | Stale data after an update, invalidation, colliding keys, cold start |
| **Parallel, async** | Ordering, races, shared state, partial failure |
| **Batching** | Empty batch, batch of one, last partial batch, one bad item |
| **New algorithm or data structure** | Empty and huge inputs, duplicates and ties, result order, number precision |
| **Lazy, streaming** | Reading twice, early exit, resources left open |
| **Deleting code** | Callers outside the repo, config and reflection, rare paths, error handling |

### The Pre-Flight Card

Before touching any source file, the agent fills out this compact contract:

```text
Metric:   <what, unit, command>
Now:      <number>
Floor:    <number> (<physics | counting | measured>; assumes ...)
Gap:      <now ÷ floor>
Goal:     <headline number>
Pairs:    <memory ≤ ...> · <behaviour: ...> · <safety: ...>
Map:      <field> → <route 1 (share of gap)>, <route 2>, ...
Barrier:  <tests green before> · <targeted end-to-end: corners ...>
```

### Lightweight Context Footprint

Big Yell stays lean inside your agent's context window: [`SKILL.md`](SKILL.md) carries the entire five-stage protocol, failure-corner matrix, and flight-plan template in **980 words** (always loaded), while [`examples.md`](examples.md) (**728 words**) loads on demand only when worked flight plans are needed.

---

## Works with Pathfinder

Big Yell pairs directly with [**Pathfinder**](https://github.com/liliMozi/pathfinder) — the 64-guide Dewey Decimal coordinate book for unlocking specialist mental models.

- **With Pathfinder installed**: Stage 3 (`Map`) routes straight into the relevant field guides (up to three) to pull exact named methods and classic traps before designing the rewrite.
- **Standalone**: Big Yell works out of the box — the agent writes down 5–8 standard engineering terms for the domain on its own before choosing routes.

---

## Installation

Big Yell is pure Markdown with zero runtime dependencies and follows the standard [`SKILL.md`](SKILL.md) directory layout.

### Codex, Antigravity, Cursor, OpenCode (`~/.agents/skills`)

```sh
# User-wide (available across every project)
git clone https://github.com/liliMozi/big-yell.git ~/.agents/skills/big-yell

# Or project-scoped (inside a single workspace)
git clone https://github.com/liliMozi/big-yell.git .agents/skills/big-yell
```

### Claude Code (`~/.claude/skills`)

```sh
# Personal skill
git clone https://github.com/liliMozi/big-yell.git ~/.claude/skills/big-yell

# Or project skill
git clone https://github.com/liliMozi/big-yell.git .claude/skills/big-yell
```

### Custom Agents

Point your agent's skill loader at [`SKILL.md`](SKILL.md) with file-read access to [`examples.md`](examples.md) in the same folder.

### Repository Layout

```text
big-yell/
├── SKILL.md           # Five stages, failure-corner table, and flight plan (980 words, loaded by the agent)
├── examples.md        # Three worked flight plans (728 words, loaded on demand)
├── README.md          # English documentation (kept out of agent context)
├── README.zh-CN.md    # Chinese documentation (大口喷理论)
├── LICENSE            # MIT License
└── assets/            # Feathered editorial illustrations
```

---

## Status, Credits & License

**Status (v0.1).** Early release — benchmarked in personal workflows across weeks of aggressive optimization, and ready for broader testing across model families and real codebases. Different model families respond very differently to bold targets, so try the same task across yours and compare.

**Credits.** The name plays on *The Big Bang Theory*: one loud, audacious prompt sets everything in motion. It nods to two late-2026 sparks — `@poteto`'s post that prompts for coding agents *"should feel a little delusional"*, and `@xQc`'s vibe-coding streams (neither is affiliated with or endorses this skill). Stage 1 borrows Elon Musk's *"idiot index"* (finished cost divided by raw-material cost) as described in Walter Isaacson's biography.

**License.** Released under the [MIT License](LICENSE).
