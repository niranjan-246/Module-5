# Hierarchical Inheritance in Python

## 🎯 Aim
To write a Python program that demonstrates **hierarchical inheritance** by collecting and displaying Employee and Patient details using a common base class.

## 📘 Description
- **Base class – `Details`:** Stores the common attributes `name` and `age`.
- **Derived class – `Employee`:** Inherits from `Details` and stores `employee_id` and `department`.
- **Derived class – `Patient`:** Inherits from `Details` and stores `patient_id` and `disease`.

Both derived classes inherit from the same base class. This is called hierarchical inheritance.

## 🧠 Algorithm
1. Start the program.
2. Define the base class `Details` with a constructor to initialize name and age.
3. Define the `Employee` class derived from `Details`, adding employee ID and department.
4. Define the `Patient` class derived from `Details`, adding patient ID and disease.
5. Read the employee details and create an Employee object.
6. Read the patient details and create a Patient object.
7. Display the details of both objects.
8. Stop the program.

## 💻 Program
```python
class Details:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def getName(self):
        return self.name

    def getAge(self):
        return self.age


class Employee(Details):
    def __init__(self, name, age, employee_id, department):
        super().__init__(name, age)
        self.employee_id = employee_id
        self.department = department

    def getEmployeeDetails(self):
        print("\nEmployee Details")
        print("Name:", self.getName())
        print("Age:", self.getAge())
        print("Employee ID:", self.employee_id)
        print("Department:", self.department)


class Patient(Details):
    def __init__(self, name, age, patient_id, disease):
        super().__init__(name, age)
        self.patient_id = patient_id
        self.disease = disease

    def getPatientDetails(self):
        print("\nPatient Details")
        print("Name:", self.getName())
        print("Age:", self.getAge())
        print("Patient ID:", self.patient_id)
        print("Disease:", self.disease)


name = input("Enter employee name: ")
age = int(input("Enter employee age: "))
employee_id = input("Enter employee ID: ")
department = input("Enter department: ")
employee = Employee(name, age, employee_id, department)

name = input("\nEnter patient name: ")
age = int(input("Enter patient age: "))
patient_id = input("Enter patient ID: ")
disease = input("Enter disease: ")
patient = Patient(name, age, patient_id, disease)

employee.getEmployeeDetails()
patient.getPatientDetails()
```

## 📤 Sample Output
```text
Enter employee name: Arun
Enter employee age: 30
Enter employee ID: E101
Enter department: Accounts

Enter patient name: Priya
Enter patient age: 25
Enter patient ID: P201
Enter disease: Fever

Employee Details
Name: Arun
Age: 30
Employee ID: E101
Department: Accounts

Patient Details
Name: Priya
Age: 25
Patient ID: P201
Disease: Fever
```

## ✅ Result
Thus, the Python program to demonstrate hierarchical inheritance using the Details, Employee, and Patient classes was executed successfully.
