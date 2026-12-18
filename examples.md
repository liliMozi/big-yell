# Big Yell examples

Three flight plans. The measured numbers ("Now") are made up for illustration. The floors are worked out and their assumptions are stated.

## 1. A ping checked against the speed of light

A server in Japan, a user in Singapore. The ask: "make the connection 100x faster."

**Floor, by physics.** Light in optical fibre travels at about 200,000 km/s, roughly two thirds of its speed in a vacuum. Tokyo to Singapore is about 5,300 km along the great circle. One way takes about 26 ms, so a round trip takes about 52 ms. Real cables run longer than the great circle, so the true floor is somewhat higher. Nothing sent through fibre beats this.

```
Metric:   round-trip time, ms, `ping -c 20 <host>` (median)
Now:      70 ms
Floor:    52 ms (physics; assumes Tokyo, great-circle path, fibre at 200,000 km/s)
Gap:      1.3
```

**Reading the gap.** At 1.3 the ping is already at the floor. Stop tuning the network. "100x faster ping" cannot exist, and saying so is the result of stage 1.

If the ping were 300 ms, the gap would be about 6. That much room points at routing (a detour through another continent), and it is worth fixing.

**Changing the problem.** The floor belongs to one round trip, not to the user's wait. A page that makes 40 round trips waits 40 times the floor. So the goal moves:

```
Metric:   time to usable page, ms, scripted browser run (median of 10)
Now:      3,000 ms (about 40 sequential round trips)
Floor:    about 52 ms (one round trip), or near 0 if served from Singapore
Gap:      about 58
Goal:     under 150 ms
Pairs:    same page content · no stale data shown after an update · server memory no worse
Map:      networks → fewer round trips (connection reuse, bundling), edge caching, move the server
Barrier:  tests green before · targeted end-to-end: update the data, reload, the new value must show (the corner that caching breaks)
```

## 2. A slow script

The ask: "this dedupe script takes 40 seconds on a 500 MB file, make it 100x faster."

**Floor, by measurement.** Time the bare work the script cannot skip: read the file once and split it into lines, nothing else. Say that takes 0.3 s on the same machine.

```
Metric:   wall time, s, `time python dedupe.py big.csv` (median of 5)
Now:      40 s
Floor:    0.3 s (measured; read and split only, same machine, warm file cache)
Gap:      about 130
Goal:     under 1 s
Pairs:    peak memory no higher than now · output byte-identical · no validation removed
Map:      software engineering → profile first; if the hot path is a list scan per row, a hash set changes the growth from quadratic to linear; then streaming, then a faster parser
Barrier:  tests green before · targeted end-to-end on a file built for the corners a hash set breaks: keys that differ only in case or trailing spaces, duplicate rows far apart, order of first appearance, empty file, last line with no newline
```

**Retry.** Round one, the hash set: 40 s to 2.1 s. Short of the goal. Mini-retro: the profile now shows parsing as the remaining cost, so the next route is the parser, not more work on the set. Round two: 0.8 s. Goal hit, pairs hold, stop.

## 3. A size goal

The ask: "delete half the codebase without breaking anything."

**Floor, by counting.** Count the lines that are reached from the entry points and exercised by the tests. Everything else is the gap. Say 60,000 lines exist and 35,000 are reached.

```
Metric:   lines of source, counted by one fixed command
Now:      60,000
Floor:    35,000 (counting; assumes test coverage reflects real use, which must be checked)
Gap:      1.7
Goal:     under 38,000
```

**Reading the gap.** Half is 30,000, which is below the floor. The honest goal is 38,000, and the plan says why. Going lower needs a different move: replace hand-written code with a library, or merge duplicate paths.

```
Pairs:    public interface unchanged · every test still present and passing · no error handling removed
Map:      software engineering → dead code, duplication, coupling; refactoring keeps behaviour, rewriting does not
Barrier:  tests green before · targeted end-to-end for what deletion breaks: callers outside the repo, code reached only through config or reflection, rarely used paths (exports, migrations, admin commands)
```
