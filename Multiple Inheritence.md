# Arithmetic Operations Using Multiple Inheritance in Python

## 🎯 Aim
To write a Python program that demonstrates **multiple inheritance** by performing addition, subtraction, and division using three classes.

## 📘 Description
- **Class `Calculation1`:** Defines the `Summation()` method.
- **Class `Calculation2`:** Defines the `Subtraction()` method.
- **Class `Derived`:** Inherits from both `Calculation1` and `Calculation2` and defines the `Division()` method.

## 🧠 Algorithm
1. Start the program.
2. Define `Calculation1` with a method to return the sum of two numbers.
3. Define `Calculation2` with a method to return the difference of two numbers.
4. Define `Derived` inheriting from both classes and add a method to perform division.
5. Read two numbers from the user.
6. Create an object of the `Derived` class.
7. Display the sum and difference.
8. If the second number is not zero, display the division result; otherwise, display an error message.
9. Stop the program.

## 💻 Program
```python
class Calculation1:
    def Summation(self, a, b):
        return a + b


class Calculation2:
    def Subtraction(self, a, b):
        return a - b


class Derived(Calculation1, Calculation2):
    def Division(self, a, b):
        return a / b


a = float(input("Enter the first number: "))
b = float(input("Enter the second number: "))

obj = Derived()

print("Addition:", obj.Summation(a, b))
print("Subtraction:", obj.Subtraction(a, b))

if b != 0:
    print("Division:", obj.Division(a, b))
else:
    print("Division is not possible because the second number is zero.")
```

## 📤 Sample Output
```text
Enter the first number: 20
Enter the second number: 5
Addition: 25.0
Subtraction: 15.0
Division: 4.0
```

Another example:
```text
Enter the first number: 10
Enter the second number: 0
Addition: 10.0
Subtraction: 10.0
Division is not possible because the second number is zero.
```

## ✅ Result
Thus, the Python program to perform addition, subtraction, and division using multiple inheritance was executed successfully.
