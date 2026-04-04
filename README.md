📘 Python Program: Custom Exception Handling (Negative Number Check)

📌 Overview

This Python program demonstrates custom exception handling using a user-defined exception.

It checks whether the entered number is negative and raises a custom error if the condition is met.

⚙️ Source Code

class NegativeNumberError(Exception):
    pass

try:
    num = int(input("Enter a number: "))

    if num < 0:
        raise NegativeNumberError

    print("You entered:", num)

except NegativeNumberError:
    print("Negative numbers are not allowed")
🧠 How It Works
1️⃣ Create Custom Exception
class NegativeNumberError(Exception):
    pass
Defines a new exception class.
Inherits from Python’s built-in Exception class.
Used to handle specific errors (negative numbers here).
2️⃣ Try Block
try:
Code inside try is executed normally.
If an error occurs, control goes to except.
3️⃣ Take User Input
num = int(input("Enter a number: "))
Takes input from the user.
Converts it into an integer.
4️⃣ Check Condition
if num < 0:
    raise NegativeNumberError
If the number is negative:
raise triggers the custom exception.
5️⃣ Print Valid Input
print("You entered:", num)
Executes only if the number is non-negative.
6️⃣ Handle Exception
except NegativeNumberError:
    print("Negative numbers are not allowed")
Catches the custom exception.
Displays an error message.
▶️ Example Execution
Case 1: Valid Input
Enter a number: 10
You entered: 10
Case 2: Negative Input
Enter a number: -5
Negative numbers are not allowed
🔑 Key Concepts Used
Custom Exceptions
Exception Handling (try-except)
Raising Exceptions (raise)
Conditional Statements
⏱️ Time Complexity

O(1) — Constant time execution.

🚀 Improved Version (With Message)
class NegativeNumberError(Exception):
    def __init__(self, message="Negative numbers are not allowed"):
        self.message = message
        super().__init__(self.message)

try:
    num = int(input("Enter a number: "))

    if num < 0:
        raise NegativeNumberError()

    print("You entered:", num)

except NegativeNumberError as e:
    print(e)
📚 Learning Outcome

After understanding this program, you will learn:

How to create custom exceptions
How to handle errors using try-except
How to control program flow using exceptions

<img width="735" height="814" alt="image" src="https://github.com/user-attachments/assets/4444d177-64a9-4283-8b45-2d83344db194" />

