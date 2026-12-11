# Constructors in Python: Welcome Message with Student Name

## 🎯 Aim
To write a Python program that creates a `Student` class with a **default (non-parameterized) constructor** and displays a welcome message with the student's name.

## 🧠 Algorithm
1. Start the program.
2. Define a class named `Student`.
3. Define a default constructor `__init__()` that accepts only `self`.
4. Read the student's name inside the constructor and store it in `self.a`.
5. Define a method named `show()` to display the constructor message and welcome message.
6. Create an object of the `Student` class.
7. Call the `show()` method.
8. Stop the program.

## 🧾 Program
```python
class Student:
    def __init__(self):
        self.a = input("Enter student name: ")

    def show(self):
        print("This is non-parameterized constructor")
        print("Welcome", self.a)


student = Student()
student.show()
```

## 📤 Sample Output
```text
Enter student name: Niran
This is non-parameterized constructor
Welcome Niran
```

## ✅ Result
Thus, the Python program to create a Student class with a default constructor and display a welcome message was executed successfully.
