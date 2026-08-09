# Tip-Calculator
Milestone 1: Python Foundations Build

# Tip Calculator Program

## Design Requirements
- Ask the user for bill amount, tip percentage, and number of people  
- Validate inputs: bill and tip must be non‑negative, people ≥ 1  
- Use a function `calculate_tip(bill, tip_percent, people)` to compute values  
- Loop to allow repeated calculations until the user exits  
- Handle invalid input with `try/except ValueError`  

## Minimum Viable Output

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


## Reflection
One challenge I faced was handling invalid input. At first, the program crashed when users typed text instead of numbers. The error message was a `ValueError`, which showed the input type was invalid. I fixed this by adding a `try/except ValueError` block, so now the program prints a clear message instead of stopping.
