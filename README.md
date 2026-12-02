# tiny-checkers

An English-draughts engine for the make.fun tiny-checkers competition: alpha-beta
search (PVS, transposition table, killer/history move ordering, full capture
extensions) under a fixed, clock-free node budget, with a material + positional
evaluation. `main.py` stores the engine as a zlib-compressed payload; it uses
only the Python 3.13 standard library. MIT licensed.
