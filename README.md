# Shortest Path Problem with Negative Cycles

A branch-and-cut algorithm for the shortest path problem on a directed graph whose
arc costs may be negative, so the graph may contain negative-cost cycles.

**Group members:** Zalán Dianovszky, Yilin Song, Fatma Ayoğlu, Swayam Sen

## Repository contents

| file | what it is |
|---|---|
| `writeup.pdf` | the written solutions of Tasks 1, 2 and 3 (`writeup.tex` is its LaTeX source) |
| `project.ipynb` | the code for the project, in a jupyter notebook |
| `test_results.csv` | results for the 245 smaller graphs (n ≤ 40) |
| `test_results_large.csv` | results for the 70 larger graphs (n = 60, 80) |
| `.python-version` | Python 3.12 |

## Running it

1. Run `uv sync` from the `Shortest-Path-Problem` folder. This creates `.venv` with
   `gurobipy` and `networkx` at the locked versions.
2. Open `Shortest-Path-Problem` as the project root.
3. Kernel picker → Select Another Kernel → Python Environments → the entry that is the
   virtual environment of this project.
4. Run the cells

### Gurobi licence

Everything except the last section runs on the size-limited licence that comes with
`gurobipy` (at most 2000 variables and 2000 constraints). The largest size tested
there, n = 40, has 1641 variables.

The n = 60, 80 section needs a free Gurobi academic WLS licence. Create it on the
Gurobi website while on the university network, download `gurobi.lic` and put it in
your home folder, where Gurobi finds it automatically. It needs an internet connection
while Gurobi runs.

**Never commit `gurobi.lic`.**

## What is where

- **Tasks 1 and 2** — in `writeup.pdf`: a graph where model (1)–(6) returns a path
  plus a negative-cost cycle, and why constraint (7) does not prevent it.
- **Task 3** — the two separation procedures for constraint (8) are explained in
  `writeup.pdf`; the branch-and-cut code (`Graph_directed`, `ShortestPathModel`) is in
  the notebook.
  - *Integer solutions:* every integer solution of (1)–(6) is one s–t path plus cycles
    that do not touch it, so following the selected arcs from each inner vertex finds
    every cycle. Added with `cbLazy`.
  - *Fractional solutions:* constraint (8) is rewritten as a cut condition and
    separated exactly by one max-flow per inner vertex. Added with `cbCut`.
- **Task 4** — in the notebook: tests on 245 random complete graphs across seven instance families
  (`nonneg`, `mixed-10`, `mixed-30`, `prize-20`, `prize-50`, `planted`, `allneg`),
  n ∈ {5, 8, 10, 15, 20, 30, 40}, 5 seeds each. Correctness is checked against an MTZ
  model and, for n ≤ 8, against brute force over all simple s–t paths. A final section
  repeats the tests at n = 60, 80 with the academic licence.

Seeds are fixed (`random.seed(1000 * n + seed)`), so the instances are reproducible.

## Results

- Both versions of the branch-and-cut return one s–t path with no cycle on all 245
  graphs, and agree with MTZ wherever the runs finished and with brute force on every graph with n ≤ 8.
- 199 of the 245 graphs have a negative-cost cycle, and on 166 of them model (1)–(6)
  alone returns a solution containing cycles. With non-negative costs it is never
  wrong and no constraint (8) is ever added.
- The `prize` families are by far the hardest: the optimal path visits only some of the
  vertices, so the solver has to decide which detours pay off.
- Separating integer solutions only solved all 245 graphs, the slowest in 2.00 s.
  Adding the fractional separation strengthens the bound on the hardest family but
  costs more time than it saves at these sizes — two runs hit the 60 s limit, and at
  n = 60, 80 seventeen did.