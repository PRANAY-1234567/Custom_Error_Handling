# Negative Number Exception Handling in Python

## Overview
This project demonstrates how to create and handle a custom exception in Python. It checks whether the user-entered number is negative and displays an error message if the number is less than zero.

## Features
- Takes an integer input from the user.
- Defines a custom exception called `NegativeNumberError`.
- Checks whether the entered number is negative.
- Raises a custom exception for negative numbers.
- Handles the exception using a `try-except` block.
- Displays the entered number if it is zero or positive.

## Technologies Used
- **Programming Language:** Python
- **Concepts:** Custom Exceptions, Exception Handling, Try-Except, Raise Statement

## Code
```python
class NegativeNumberError(Exception):
    pass

try:
    num = int(input("Enter Number: "))

    if num < 0:
        raise NegativeNumberError

    print("You entered:", num)

except NegativeNumberError:
    print("Negative numbers are not allowed")
```

## How to Run

1. Make sure Python is installed on your system.
2. Clone this repository:
   ```bash
   git clone <your-repository-url>
   ```
3. Open the project folder.
4. Run the Python file:
   ```bash
   python main.py
   ```

## Example Output

**Example 1: Positive Number**
```text
Enter Number: 10
You entered: 10
```

**Example 2: Negative Number**
```text
Enter Number: -5
Negative numbers are not allowed
```

**Example 3: Zero**
```text
Enter Number: 0
You entered: 0
```

## Learning Outcomes
- Understanding custom exception creation.
- Learning how to raise exceptions using `raise`.
- Handling custom exceptions using `try-except`.
- Understanding basic input validation in Python.

## Author
Pranay Vishwanath Jadhao
