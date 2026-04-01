# Constraint Satisfaction Problems (CSP) AI Assignment

This repository section contains Python scripts solving classic Artificial Intelligence problems modeled as Constraint Satisfaction Problems (CSPs).

## Files Included

- **`csp.py`**: A generic and reusable Backtracking Search algorithm. It contains the base `CSP` logic handling Variables, Domains, and Constraints evaluation.
- **`australia_coloring.py`**: Solves the classic Map Coloring problem for the 7 principal states and territories of Australia (`WA`, `NT`, `SA`, `Q`, `NSW`, `V`, `T`) using 3 colors.
- **`telangana_coloring.py`**: A more complex application of the Map Coloring problem applied to the 33 distinct districts of Telangana, India.
- **`telangana_graph.py`**: A visualization helper script utilizing `networkx` and `matplotlib` to plot the planar graph and render the output from `telangana_coloring.py` as a colored node graph representation. It outputs the plot as `telangana_map_solution.png`.
- **`sudoku_csp.py`**: Solves a standard 9x9 Sudoku puzzle based on exact grid presets. It enforces 27 AllDiff constraints across all elements in rows, columns, and 3x3 grids.
- **`cryptarithmetic.py`**: A solver for the `TWO + TWO = FOUR` crypt-analysis puzzle. It verifies all math operations iteratively while satisfying distinct-letter-to-digit constraints (`AllDiff(T, W, O, F, U, R)`) and non-zero-leading constraints.

## How to Run

Ensure you have activated your virtual environment before running the standalone python scripts. For visual plots, `networkx` and `matplotlib` are required.

```powershell
# 1. Map Coloring for Australia
python australia_coloring.py

# 2. Map Coloring for Telangana (Terminal output)
python telangana_coloring.py

# 2a. Map Coloring for Telangana (Graphical PNG Visualization)
pip install networkx matplotlib
python telangana_graph.py

# 3. Sudoku using CSP
python sudoku_csp.py

# 4. Cryptarithmetic (TWO+TWO=FOUR)
python cryptarithmetic.py
```
