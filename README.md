*This project has been created as part of the 42 curriculum by alcacere, gigarcia.*

<div align="center">

# push_swap

**Sorting integers with two stacks and a limited set of operations, in as few moves as possible.**

![42 Madrid](https://img.shields.io/badge/42-Madrid-000000?style=flat-square&logo=42&logoColor=white)
![Language](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![Bonus](https://img.shields.io/badge/bonus-checker-blueviolet?style=flat-square)

</div>

---

## Description

push_swap receives a list of integers in stack **A** and prints a sequence of instructions that sorts it, using only a second, empty stack **B** and these operations:

| Group | Instructions | Effect |
| :--- | :--- | :--- |
| Swap | `sa` `sb` `ss` | Swap the top two elements |
| Push | `pa` `pb` | Move the top element to the other stack |
| Rotate | `ra` `rb` `rr` | Shift all elements up: the first becomes the last |
| Reverse rotate | `rra` `rrb` `rrr` | Shift all elements down: the last becomes the first |

The challenge is to produce a valid sequence with as few instructions as possible.

### Adaptive strategy

Before sorting, the program measures a **disorder metric**: the fraction of pairs of elements that are out of order, from 0 (sorted) to 1 (reversed). It then picks a strategy:

| Disorder | Strategy | Approach |
| :--- | :--- | :--- |
| < 0.2 | **simple** | Optimal sequences for 2–3 elements. For larger inputs, the smallest element is pushed to B until 3 remain, those 3 are sorted, and everything is pushed back with `pa`. |
| 0.2 – 0.5 | **medium** (chunking) | Values are converted to indices and pushed to B in chunks (15 for n ≤ 100, 35 above), rotating some of them on the way. A is then rebuilt by pulling the largest index back from B each time. |
| ≥ 0.5 | **complex** (quicksort) | Recursive partitioning around a median pivot (`quicksort_a` / `quicksort_b`). Elements are split between the stacks, rotations are undone with `rra` / `rrb`, and segments of 3 or fewer use hand-tuned minimal sequences. |

A strategy can also be forced with a flag, and a benchmark mode prints statistics to standard error.

## Authors and work split

Based on the git history:

**alcacere**
- Project structure, data structures and the TDD setup for parsing
- Input parsing and validation (`src/setup/parsing.c`): numbers, duplicates, INT overflow
- Stack utilities and memory management
- The stack operations (`src/operations/`)
- The simple and medium algorithms and the quicksort core (`complex.c`)
- The disorder metric, strategy flags and benchmark logic

**gigarcia**
- Makefile and integration
- Bonus `checker`
- Benchmark output (`output_bench.c`)
- Quicksort cases and helpers (`quicksort_cases_a.c`, `quicksort_cases_b.c`, `complex_utils.c`)
- Fixes to flag and error handling, and the original README

## Instructions

libft is included as a git submodule ([gigarcia1/42_libft](https://github.com/gigarcia1/42_libft)), so clone with `--recurse-submodules`:

```bash
git clone --recurse-submodules https://github.com/alcacere/new_push_swap.git
cd new_push_swap
make          # builds ./push_swap
make bonus    # builds ./checker
make clean    # removes object files
make fclean   # removes object files and binaries
make re       # full rebuild
```

### Usage

```bash
./push_swap 2 1 3 6 5 8 4
# prints the instructions, one per line: sa, pb, ra, …

./push_swap 2 1 3 6 5 8 4 | ./checker 2 1 3 6 5 8 4
# OK if the instructions sort the stack, KO otherwise

./push_swap 1 2 three 4
# Error
```

### Flags

| Flag | Effect |
| :--- | :--- |
| `--simple` / `--medium` / `--complex` | Force one strategy |
| `--adaptive` | Choose the strategy from the disorder metric (the default) |
| `--bench` | Print the disorder, the strategy used and operation counts to stderr |

```bash
ARG=$(shuf -i 1-1000 -n 100 | tr '\n' ' ')
./push_swap --bench $ARG | ./checker $ARG
```

Invalid input (a non-integer, a duplicate or a value outside the `int` range) prints `Error` to standard error.

## Project structure

```text
new_push_swap/
├── Makefile
├── include/        # push_swap.h, algorithms.h, instructions.h
├── src/
│   ├── main.c      # flags, disorder metric and strategy selection
│   ├── setup/      # parsing, flags, stack initialisation, memory
│   ├── operations/ # sa/sb/ss, pa/pb, ra/rb/rr, rra/rrb/rrr, output, bench
│   └── algorithms/ # simple, medium, complex (quicksort), metrics
├── bonus/          # checker: reads instructions from stdin, prints OK or KO
└── libft/          # submodule: gigarcia1/42_libft
```

## Resources

- The 42 push_swap subject
- [Quicksort — Wikipedia](https://en.wikipedia.org/wiki/Quicksort)
- [Inversions (disorder measure) — Wikipedia](https://en.wikipedia.org/wiki/Inversion_(discrete_mathematics))

**Use of AI:** AI assistance was used for non-code tasks: writing and translating this README and explaining the algorithmic choices in plain language. All source code was written and reviewed by the authors.
