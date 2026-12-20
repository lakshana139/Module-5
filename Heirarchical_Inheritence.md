# Hierarchical Inheritance in Python

This Python project demonstrates **Hierarchical Inheritance** using a base class `Details` and two derived classes `Employee` and `Patient`. The program collects and displays details for both employees and patients.

## 🎯 Aim

To write a Python program that uses **Hierarchical Inheritance** to input and display **Employee** and **Patient** details.

## 📘 Description

- **Base Class:** `Details`
  - Stores common attributes: `name`, `age`
  - Provides methods: `getName()`, `getAge()`

- **Derived Class 1:** `Employee`
  - Inherits from `Details`
  - Adds: `employee_id`, `department`
  - Method: `getEmployeeDetails()`

- **Derived Class 2:** `Patient`
  - Inherits from `Details`
  - Adds: `patient_id`, `disease`
  - Method: `getPatientDetails()`

## 🧠 Algorithm

1. Create base class `Details` with common attributes.
2. Create `Employee` class extending `Details`, adding employee-specific data.
3. Create `Patient` class extending `Details`, adding patient-specific data.
4. Get user input for employee and patient data.
5. Display collected information using class methods.

## Program
```
class Details:
    def getName(self):
        self.name = input("Enter name: ")
    def getAge(self):
        self.age = input("Enter age: ")

class Employee(Details):
    def getEmployeeDetails(self):
        self.getName()
        self.getAge()
        self.employee_id = input("Enter employee id: ")
        self.department = input("Enter department: ")
        print("Employee:", self.name, self.age, self.employee_id, self.department)

class Patient(Details):
    def getPatientDetails(self):
        self.getName()
        self.getAge()
        self.patient_id = input("Enter patient id: ")
        self.disease = input("Enter disease: ")
        print("Patient:", self.name, self.age, self.patient_id, self.disease)

e = Employee()
e.getEmployeeDetails()

p = Patient()
p.getPatientDetails()
```

## Sample Output
```
Enter name: Lakshana
Enter age: 20
Enter employee id: E101
Enter department: CSE
Employee: Lakshana 20 E101 CSE
Enter name: Priya
Enter age: 22
Enter patient id: P201
Enter disease: Fever
Patient: Priya 22 P201 Fever
```
#result
Thus the python program is excecuted and verified.
