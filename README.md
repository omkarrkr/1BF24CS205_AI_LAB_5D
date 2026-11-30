# AI Laboratory - 5D

A collection of Artificial Intelligence laboratory programs implemented in Python. This repository demonstrates classical search algorithms, game-playing strategies, logical reasoning, and inference techniques through small, standalone command-line experiments.

## Repository Structure

| Experiment | Directory | Algorithm / Topic |
|---|---|---|
| A* Search | `A*_Problem/` | Informed graph search using `g(n) + h(n)` |
| 8-Puzzle | `8_Puzzle_Problem/` | A* search with the Manhattan-distance heuristic |
| Iterative Deepening Search | `IDS/` | Depth-limited DFS repeated with increasing limits |
| Hill Climbing | `Hill_Climbing_Algorithm/` | N-Queens conflict heuristic demonstration |
| Simulated Annealing | `Simulated_Annealing/` | Probabilistic 8-puzzle search with cooling |
| Vacuum Cleaner Agent | `Vacuum_Cleaner_Agent/` | Simple reflex agent for two rooms |
| Tic-Tac-Toe | `TIC_TAC_TOE/` | Human versus a rule-based bot |
| Tic-Tac-Toe Alpha-Beta | `Tic_tak_toe_alpha_beta/` | Optimal move search with alpha-beta pruning |
| Connect Four Alpha-Beta | `Coloured_checker_alpha_beta/` | 6x7 minimax game with depth-limited search |
| Truth Table Entailment | `Truth_Table/` | Propositional truth-table and entailment check |
| FOL to CNF | `Fol_to_CNF/` | Basic first-order implication-to-CNF demonstration |
| Unification | `Unification/` | First-order term unification with substitution |
| Resolution | `Resolution/` | Clause resolution and empty-clause detection |
| Forward Chaining | `Fwd_bwd_chaining/` | Interactive rule-based inference with substitutions |

## Requirements

- Python 3
- No third-party packages

The programs use only the Python standard library. Run commands from the repository root.

## Running the Programs

### A* Search

```bash
python3 A*_Problem/code.py
```

Finds a least-cost path from `S` to `G` in the example graph.

### 8-Puzzle

```bash
python3 8_Puzzle_Problem/code.py
```

Uses A* and Manhattan distance to solve the configured 3x3 puzzle, printing every state in the solution path.

### Iterative Deepening Search

```bash
python3 IDS/code.py
```

Searches the example graph from `A` to `F`, reporting each depth limit.

### Hill Climbing: N-Queens

```bash
python3 Hill_Climbing_Algorithm/N_Queens_code.py
```

Displays the prepared sequence of N-Queens boards and the number of conflicts in each state.

### Simulated Annealing

```bash
python3 Simulated_Annealing/code.py
```

Attempts to move a 3x3 puzzle into the goal state using random neighbor selection and temperature-based acceptance.

### Vacuum Cleaner Agent

```bash
python3 Vacuum_Cleaner_Agent/code.py
```

Prompts for the cleanliness of rooms A and B and the agent's starting position, then cleans both rooms.

### Tic-Tac-Toe

```bash
python3 TIC_TAC_TOE/Code.py
```

Human player `X` enters positions 1-9 in response to prompts. Bot player `O` uses immediate win, block, center, corner, and fallback strategies.

### Tic-Tac-Toe with Alpha-Beta Pruning

```bash
python3 Tic_tak_toe_alpha_beta/Tic_tac_toe_alpha_beta.py
```

Human player `X` competes against bot player `O`. Enter positions 0-8.

### Connect Four with Alpha-Beta Pruning

```bash
python3 Coloured_checker_alpha_beta/Coloyred_cehcker_alpha_beta.py
```

Human player `R` enters a column from 0-6. The program uses minimax with alpha-beta pruning and a depth limit of three for the yellow bot.

### Propositional Truth Table

```bash
python3 Truth_Table/Truth_table.py
```

Evaluates `P -> Q`, `Q -> R`, and fact `P`, then checks whether `R` is entailed.

### FOL to CNF

```bash
python3 Fol_to_CNF/Fol_to_CNF.py
```

Prints the configured FOL expression and the repository's simplified conversion stages.

### First-Order Unification

```bash
python3 Unification/Unification.py
```

Attempts to unify `Parent(x, john)` and `Parent(mary, y)`, printing the resulting substitution.

### Resolution

```bash
python3 Resolution/Resolution.py
```

Runs resolution on the example clauses and reports whether the goal is proved.

### Forward Chaining

```bash
python3 Fwd_bwd_chaining/Fwd_bck.py
```

The program is interactive:

1. Enter the number of rules.
2. Enter rules in the form `P(x) & Q(x) -> R(x)`.
3. Enter the number of facts.
4. Enter facts such as `P(john)` or `Q(john)`.
5. Enter the query to prove.

It uses forward-style repeated derivation, unification, and substitutions.

## Output Screenshots

The repository includes one PNG output or demonstration screenshot for most experiments:

- `A*_Problem/image.png`
- `8_Puzzle_Problem/image.png`
- `IDS/image.png`
- `Hill_Climbing_Algorithm/image.png`
- `Simulated_Annealing/image.png`
- `Vacuum_Cleaner_Agent/image.png`
- `TIC_TAC_TOE/output_ss.png`
- `Tic_tak_toe_alpha_beta/tic_tac_toe_alpha_beta.png`
- `Coloured_checker_alpha_beta/Coloured_checkers_alpha_beta.png`
- `Truth_Table/Truth_Table.png`
- `Fol_to_CNF/Fol_to_Cnf.png`
- `Unification/Unification.png`
- `Resolution/Resolution..png`
- `Fwd_bwd_chaining/Fwd_Bwd_Chaining..png`

## Learning Coverage

- Uninformed and informed search
- Heuristic and local search
- Adversarial game search
- Alpha-beta pruning
- Propositional logic and entailment
- First-order logic concepts
- CNF conversion and resolution
- Unification and substitution
- Rule-based forward inference
- Reflex agents

## Notes

The programs are standalone teaching demonstrations. Several examples use hard-coded graphs, states, rules, or depths and can be modified directly in each Python file. Input validation and general-purpose command-line interfaces vary by experiment.
