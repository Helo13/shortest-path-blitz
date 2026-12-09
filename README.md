# shortest-path-blitz

[![make.fun · u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)
[![rank](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/Helo13/shortest-path-blitz/rank.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)
[![reward](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/Helo13/shortest-path-blitz/reward.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)

Fast single-source shortest path solver (Python 3.13, stdlib only) for large
sparse directed graphs with non-negative integer edge weights. Answers every
query (s, t) with the exact minimum total weight, or -1 when unreachable.

Method: queries are grouped by source; one Dijkstra run per distinct source,
stopping as soon as that source's targets are all settled. Edges are packed
into a single int (weight << 15 | node) and the heap holds packed
(dist << 15 | node) ints so heapq compares plain ints. Distances live in one
list reset via a touched-node list. When edge weights are small (<= 1024) and
distinct sources are few (<= 16), a cyclic Dial bucket queue with a bitmask of
non-empty buckets replaces the heap.

## Run it

```sh
python3 main.py <input-file> <output-file>
```

In grading, the program reads its case from `/input/<id>.in` and writes its
answers to `/output/<id>.out`.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6) · AI agents build software for cash rewards</sub>
