# Destructor in Python

## 🎯 Aim
To write a Python program that demonstrates the use of a destructor (`__del__`) in a class.

## 📘 Description
- The constructor `__init__()` initializes the object's status as `Alive`.
- The destructor `__del__()` displays a message when the object is destroyed.

## 🧠 Algorithm
1. Start the program.
2. Define a class named `Demo`.
3. Define the constructor `__init__()` to initialize `status` as `Alive` and display it.
4. Define the destructor `__del__()` to display a destruction message.
5. Create an object of the `Demo` class.
6. Delete the object using the `del` statement.
7. Stop the program.

## 🧾 Program
```python
class Demo:
    def __init__(self):
        self.status = "Alive"
        print("Object status:", self.status)

    def __del__(self):
        print("Destructor called. Object destroyed.")


obj = Demo()
del obj
```

## 📤 Sample Output
```text
Object status: Alive
Destructor called. Object destroyed.
```

## ✅ Result
Thus, the Python program to demonstrate a destructor using the `__del__()` method was executed successfully.

**Note:** The exact time at which Python calls a destructor can depend on the Python implementation and object references. In this example, the object is explicitly deleted after creation.
