# Tip Calculator

Milestone 1: Python Foundations Build

A Python command-line program that calculates the tip, total bill, and per-person share for a meal. It is written as a Jupyter notebook (`TipCalculator.ipynb`).

## Design Requirements

- Ask the user for bill amount, tip percentage, and number of people
- Validate inputs: bill and tip must be non-negative, people ≥ 1
- Use a function `calculate_tip(bill, tip_percent, people)` to compute values
- Loop to allow repeated calculations until the user exits
- Handle invalid input with `try/except ValueError`

## Requirements

- Python 3.x
- Jupyter Notebook or JupyterLab (or run the code as a plain Python script)

Install Jupyter if needed:

```bash
pip install jupyter
```

## How to Run

1. Open `TipCalculator.ipynb` in Jupyter.
2. Run all cells from top to bottom (Kernel → Restart & Run All).
3. Enter the bill amount, tip percentage, and number of people when prompted.
4. Enter `y` to calculate again, or `n` to end the program.

## Minimum Viable Output

```
Enter bill amount: 1200
Enter tip percentage: 10
Split among how many people? 4

--- Tip Calculator ---
Bill: ₱1200.00
Tip (10%): ₱120.00
Total: ₱1320.00
Each person pays: ₱330.00

Do another calculation? (y/n): n
Program ended.
```

## How It Works

**`calculate_tip(bill, tip_percent, people)`** is the core function:

1. Checks that the bill and tip are not negative and that there is at least one person. If any check fails, it returns `None` for all three values.
2. Calculates the tip as `bill × (tip_percent / 100)`.
3. Calculates the total as `bill + tip`.
4. Calculates each person's share as `total / people`.
5. Returns the tip, total, and per-person amount.

**`main()`** handles user interaction:

- Repeatedly asks for the three inputs inside a `try` block.
- Converts the bill and tip to `float` and the number of people to `int`.
- Prints an error message if the inputs are invalid or non-numeric.
- Asks whether to run another calculation, and ends when the user does not enter `y`.

## Notes

- Amounts are shown in Philippine pesos (₱), rounded to two decimal places for display. The calculations themselves are not rounded, so small rounding differences are possible when splitting the total.
- The program does not enforce a maximum tip percentage or a maximum number of people.

## Reflection

One challenge I faced was handling invalid input. At first, the program crashed when users typed text instead of numbers. The error message was a `ValueError`, which showed the input type was invalid. I fixed this by adding a `try/except ValueError` block, so now the program prints a clear message instead of stopping.
