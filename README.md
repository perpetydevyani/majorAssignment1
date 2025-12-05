# Employee Salary Report System

This project generates a detailed salary report for multiple employees based on their hourly wage and weekly working hours.  
It calculates the basic salary, gross salary, tax deductions, and categorizes each employee into a salary bracket.

---

## 📌 Features

- Takes multiple employee details as input  
- Calculates:
  - **Basic Salary** (Hourly Rate × Hours per Week × 4 weeks)
  - **Gross Salary** (Basic Salary + 10% Allowance)
  - **Tax Deducted** (10% of Gross Salary)
  - **Salary Bracket** (Low / Middle / High income)
- Displays a clean and structured report for each employee  

---

## 🧮 Salary Formula Used

- **Basic Salary** = hourly_rate × hours_per_week × 4  
- **Gross Salary** = basic_salary + (10% of basic_salary)  
- **Tax Deducted** = 10% of gross_salary  
- **Salary Bracket**:
  - Less than ₹30,000 → Low income  
  - ₹30,000–₹60,000 → Middle income  
  - Above ₹60,000 → High income  

---

## 📤 Sample Output

======= EMPLOYEE SALARY REPORT =======

Enter details for Employee 1:
Name: Jatin
Hourly Rate: 200
Hours per Week: 28

Enter details for Employee 2:
Name: Lata
Hourly Rate: 300
Hours per Week: 58

Enter details for Employee 3:
Name: Sanjay
Hourly Rate: 400
Hours per Week: 49

Employee: Jatin
  Basic Salary   : Rs. 22400.00
  Gross Salary   : Rs. 24640.00
  Tax Deducted   : Rs. 2240.00
  Salary Bracket : Low income
-------------------------------------
Employee: Lata
  Basic Salary   : Rs. 48000.00
  Gross Salary   : Rs. 52800.00
  Tax Deducted   : Rs. 4800.00
  Salary Bracket : Middle income
-------------------------------------
Employee: Sanjay
  Basic Salary   : Rs. 64000.00
  Gross Salary   : Rs. 67200.00
  Tax Deducted   : Rs. 9600.00
  Salary Bracket : Middle income
-------------------------------------

