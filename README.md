# Advent of Code 2022 – Day 4

Solutions to Advent of Code 2022, Day 4 ("Camp Cleanup"), in Python.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Advent of Code](https://img.shields.io/badge/Advent%20of%20Code-2022-0f0f23?style=flat-square)

## Overview

Each input line holds two section ranges assigned to a pair of Elves, such as `2-4,6-8`. Part 1 counts pairs where one range fully contains the other; Part 2 counts pairs whose ranges overlap at all.

## Approach

Each line is split on `,` and `-` to get the two ranges, which are expanded into lists of section IDs. Part 1 uses `all()` to check whether every section of one range is in the other. Part 2 uses `any()` to check for at least one shared section.

## What's inside

| File | Description |
|------|-------------|
| [Solution_part_1.py](Solution_part_1.py) | Part 1: full containment (`all`) |
| [Solution_part_2.py](Solution_part_2.py) | Part 2: any overlap (`any`) |

## Tech stack

- Python 3 (standard library only)

## How to run

The scripts read the puzzle input from `input.txt` in the current directory. The input is not included in this repository; download your own from [adventofcode.com/2022/day/4](https://adventofcode.com/2022/day/4).

The scripts end with a bare `counter` expression (notebook style), so run them in an interactive session or Jupyter to see the result:

```bash
python -i Solution_part_1.py
>>> counter
```

## Project structure

```
.
├── Solution_part_1.py
└── Solution_part_2.py
```

---

Built by [Abdullah Khan](https://abdullahkhan-data.github.io) · [LinkedIn](https://www.linkedin.com/in/ak901d)
