# python-fibonacci-series-
❓ Questions & Answers

#1. How will you deal when a user inputs '0'?
If the user inputs `0` (or a negative number), the program displays a message stating that the input must be a positive integer greater than zero, or returns an empty list.

 2. How will you deal when a user inputs '1'?
If the user inputs `1`, the program simply returns the first term of the sequence: `[0]`.

 3. Which loops and statements do you use for iterations?
* **Conditional statements (`if`, `elif`, `else`):** Used to handle base cases (inputs like 0, 1, or negative numbers).
* **Loop (`while` or `for`):** A loop runs for `n` iterations to compute each next term by adding the two previous numbers (`c = a + b`).


 💻 Python Code

```python
# Get user input
n_terms = int(input("Enter the number of terms: "))

# Initialize first two terms
a, b = 0, 1
count = 0

# Check user input
if n_terms <= 0:
    print("Please enter a positive integer greater than 0.")
elif n_terms == 1:
    print("Fibonacci sequence up to 1 term:")
    print(a)
else:
    print("Fibonacci sequence:")
    while count < n_terms:
        print(a, end=" ")
        nth = a + b
        # Update values
        a = b
        b = nth
        count += 1
