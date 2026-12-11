# Multilevel Inheritance Example in Python

## 🎯 Aim
To write a Python program that demonstrates **multilevel inheritance** to collect and display a person's name, age, and location.

## 📘 Description
- **Parent class – `Parent`:** Initializes and stores the person's name.
- **Child class – `Child`:** Inherits from `Parent` and adds the person's age.
- **Grandchild class – `Grandchild`:** Inherits from `Child` and adds the person's location.

This creates an inheritance chain: Parent → Child → Grandchild.

## 🧠 Algorithm
1. Start the program.
2. Define the `Parent` class with a constructor to initialize the name and a method to return it.
3. Define the `Child` class derived from `Parent`; use `super()` to initialize the name and add age.
4. Define the `Grandchild` class derived from `Child`; use `super()` to initialize name and age, and add location.
5. Read the name, age, and location from the user.
6. Create an object of the `Grandchild` class.
7. Display all three details using the class methods.
8. Stop the program.

## 💻 Program
```python
class Parent:
    def __init__(self, name):
        self.name = name

    def getName(self):
        return self.name


class Child(Parent):
    def __init__(self, name, age):
        super().__init__(name)
        self.age = age

    def getAge(self):
        return self.age


class Grandchild(Child):
    def __init__(self, name, age, location):
        super().__init__(name, age)
        self.location = location

    def getLocation(self):
        return self.location


name = input("Enter name: ")
age = int(input("Enter age: "))
location = input("Enter location: ")

person = Grandchild(name, age, location)

print("\nName:", person.getName())
print("Age:", person.getAge())
print("Location:", person.getLocation())
```

## 📤 Sample Output
```text
Enter name: Niran
Enter age: 20
Enter location: Puducherry

Name: Niran 
Age: 20
Location: Puducherry
```

## ✅ Result
Thus, the Python program to demonstrate multilevel inheritance and display a person's name, age, and location was executed successfully.
