# Functional Treat — Data Analyzer and Transformer

## Description
A menu-driven console program that analyses and transforms **1D and 2D lists**
while showcasing built-in functions, user-defined functions, `*args`,
`**kwargs`, `__doc__`, recursion, lambda functions, the `global` keyword,
multiple return values, and sorting with `sort()` vs `sorted()`.

## Features
- **Input Data** — manual 1D / 2D entry or two ready-made sample datasets.
- **Built-in Summary** — `len()`, `sum()`, `min()`, `max()`, `sorted()`.
- **Recursion** — factorial and Fibonacci, both implemented purely recursively.
- **Lambda Filter** — `filter(lambda x: …)` with ≥ / < threshold modes.
- **Lambda Map** — `map(lambda x: …)` to square, double, multiply, add, or stringify.
- **Sorting** — `list.sort()` (in-place, 1D) and `sorted()` (new list, 2D rows).
- **Multiple Returns** — `get_dataset_statistics()` returns `(min, max, sum, avg)`.
- **Advanced** — `*args` demo, `**kwargs` dataset-summary, duplicate & unique finders.
- **__doc__ Viewer** — prints every function's docstring from the menu.
- **2D Grid** — formatted display of a nested list.
- **Exit Option** — option 11 in the main menu.

## Project Structure
Functional-Treat/
│
├── functional_treat.py
├── README.md
└── sample_output.txt (optional)

## Assumptions
- Console-based; no third-party dependencies required.
- `DATASET` is a module-level global holding a 1D list or a 2D nested list.
- Numeric input is parsed as `int` when there is no `.`, otherwise `float`.
- Factorial is defined for `n >= 0`; Fibonacci is 0-indexed.
- Lambda filter option **1** = "≥ threshold"; option **2** = "< threshold".
- `sort()` mutates the global `DATASET` in place (1D). `sorted()` returns a new
  list of sorted rows for 2D data — the original `DATASET` is unchanged.
- Empty dataset => friendly "No data available" messages (no crash).

## How to Run
```bash
python functional_treat.py

## Concepts Demonstrated

| Concept | Where |
| --- | --- |
| Built-in functions | `display_data_summary()` |
| User-defined functions | `find_duplicates()`, `find_unique()`, `flatten_2d()`, … |
| `*args` | `show_args_demo(*args)` |
| `**kwargs` | `show_kwargs_demo(**kwargs)` |
| `__doc__` | `show_function_documentation()` |
| Recursion | `calculate_factorial()`, `calculate_fibonacci()` |
| Lambda | `filter(lambda …)`, `map(lambda …)` |
| `global` keyword | `update_global_summary()` |
| Multiple return values | `get_dataset_statistics()` |
| 1D / 2D lists | `input_data()`, `display_2d_grid()` |
| `sort()` vs `sorted()` | `sort_data()` |

Welcome to the Data Analyzer and Transformer Program

==========================================================
   Welcome to the Data Analyzer and Transformer Program
==========================================================
Main Menu:
 1.  Input Data
 2.  Display Data Summary (Built-in Functions)
 3.  Calculate Factorial / Fibonacci (Recursion)
 4.  Filter Data by Threshold (Lambda + filter)
 5.  Transform Data (Lambda + map)
 6.  Sort Data
 7.  Display Dataset Statistics (Return Multiple Values)
 8.  Advanced Operations (*args, **kwargs, duplicates, unique)
 9.  Show Function Documentation (__doc__)
10.  Display 2D Grid (if 2D)
11.  Exit Program
==========================================================
Please enter your choice: 1

--- Input Data ---
1. Enter 1D array manually
2. Enter 2D array manually
3. Use sample 1D data
4. Use sample 2D data
5. Go Back
Enter your choice: 1
Enter data for a 1D array (separated by spaces): 34 12 56 78 43 21 90
Data has been stored successfully!

Press Enter to continue...

==========================================================
Please enter your choice: 2

Data Summary (built-in functions):
  Total elements    : 7
  Minimum value     : 12
  Maximum value     : 90
  Sum of all values : 334
  Average value     : 47.71
  Sorted (preview)  : [12, 21, 34, 43, 56] ...
  Data type         : 1D

Press Enter to continue...

==========================================================
Please enter your choice: 3

--- Recursion Demonstration ---
1. Factorial
2. Fibonacci
3. Go Back
Enter your choice: 1
Enter a number to calculate its factorial: 5
Factorial of 5 is: 120

Press Enter to continue...

==========================================================
Please enter your choice: 4
Enter a threshold value to filter data: 50

Filter mode:
1. Values >= threshold
2. Values <  threshold
Enter your choice: 1

Filtered Data (values >= 50):
56, 78, 90

Press Enter to continue...

==========================================================
Please enter your choice: 5

--- Transform Data (Lambda + map) ---
1. Square each value
2. Double each value
3. Multiply by a custom factor
4. Add a custom constant
5. Convert all values to strings
Enter your choice: 2

Transformed Data (doubled):
[68, 24, 112, 156, 86, 42, 180]

Press Enter to continue...

==========================================================
Please enter your choice: 6

--- Sort Data ---
1. Ascending
2. Descending
Enter your choice: 1

1D Data sorted in Ascending order (list.sort() in-place):
   [12, 21, 34, 43, 56, 78, 90]

Press Enter to continue...

==========================================================
Please enter your choice: 7

Dataset Statistics (multiple return values):
  Minimum value     : 12
  Maximum value     : 90
  Sum of all values : 334
  Average value     : 47.71

Press Enter to continue...

==========================================================
Please enter your choice: 8

--- Advanced Operations ---
1. Demonstrate *args
2. Demonstrate **kwargs (Dataset Summary)
3. Find duplicates
4. Find unique values
5. Show function documentation (__doc__)
6. Go Back
Enter your choice: 1

--- *args Demonstration ---
Number of arguments received: 6
  Argument 1: 10
  Argument 2: 20
  Argument 3: 30
  Argument 4: 'hello'
  Argument 5: 3.14
  Argument 6: True
Sum of numeric arguments: 63.14

--- Advanced Operations ---
Enter your choice: 2

--- **kwargs Demonstration ---
  total_values: 7
  overall_mean: 47.71
  is_2d: False
  shape: (7,)
  data_source: User input / sample

--- Advanced Operations ---
Enter your choice: 6

Press Enter to continue...

==========================================================
Please enter your choice: 11

Thank you for using the Data Analyzer and Transformer Program. Goodbye!

## Author

[Srushti Chauhan]