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
~~~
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
        print("Employee Name:", self.getName())
        print("Employee Age:", self.getAge())
        print("Employee ID:", self.employee_id)
        print("Department:", self.department)
class Patient(Details):
    def __init__(self, name, age, patient_id, disease):
        super().__init__(name, age)
        self.patient_id = patient_id
        self.disease = disease
    def getPatientDetails(self):
        print("Patient Name:", self.getName())
        print("Patient Age:", self.getAge())
        print("Patient ID:", self.patient_id)
        print("Disease:", self.disease)
name = input()
age = int(input())
employee_id = input()
department = input()
e = Employee(name, age, employee_id, department)
name = input()
age = int(input())
patient_id = input()
disease = input()
p = Patient(name, age, patient_id, disease)
print("Employee Details:")
e.getEmployeeDetails()
print("Patient Details:")
p.getPatientDetails()
~~~
## Sample Output
<img width="548" height="426" alt="image" src="https://github.com/user-attachments/assets/be54a88f-3ad3-4c1e-b0be-ad6231c740e5" />

## Result 
Thus the Given Program is Successfully Done
