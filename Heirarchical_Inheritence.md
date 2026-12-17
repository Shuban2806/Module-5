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

        print("Department:", self.department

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

emp = Employee(
    input("Enter employee name: "),

    int(input("Enter employee age: ")),

    input("Enter employee ID: "),

    input("Enter department: ")

)
pat = Patient(
    input("Enter patient name: "),

    int(input("Enter patient age: ")),

    input("Enter patient ID: "),

    input("Enter disease: ")
)

# Display details
emp.getEmployeeDetails()
pat.getPatientDetails()
```

## Sample Output
Enter employee name: Arun
Enter employee age: 30
Enter employee ID: E101
Enter department: HR
Enter patient name: Meena
Enter patient age: 25
Enter patient ID: P201
Enter disease: Fever

Employee Details
Name: Arun
Age: 30
Employee ID: E101
Department: HR

Patient Details
Name: Meena
Age: 25
Patient ID: P201
Disease: Fever
## Result
Thus, a Python program using hierarchical inheritance to input and display employee and patient details was written and executed successfully, and the output was verified.
