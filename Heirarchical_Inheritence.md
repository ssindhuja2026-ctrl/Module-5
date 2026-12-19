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
class Details:
    def get_details(self):
        self.name = input("Enter name: ")
        self.age = int(input("Enter age: "))

class Employee(Details):
    def get_employee(self):
        self.salary = int(input("Enter salary: "))

    def show(self):
        print("Employee Details:", self.name, self.age, self.salary)

class Patient(Details):
    def get_patient(self):
        self.disease = input("Enter disease: ")

    def show(self):
        print("Patient Details:", self.name, self.age, self.disease)

e = Employee()
print("Enter Employee Details")
e.get_details()
e.get_employee()
e.show()

p = Patient()
print("Enter Patient Details")
p.get_details()
p.get_patient()
p.show()
## Sample Output
<img width="372" height="240" alt="image" src="https://github.com/user-attachments/assets/b9d62fcf-6fc7-4420-ab73-ee44b9ae106b" />
## result

Thus, a Python program that uses **Hierarchical Inheritance** to input and display **Employee** and **Patient** details.

