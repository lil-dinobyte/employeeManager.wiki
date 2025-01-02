## Sequence Diagram 📈

The following sequence diagram illustrates the process of generating payroll, including interactions with external systems like the **Absence System** and the **Banking System.**

![imagen](https://github.com/user-attachments/assets/bf8c2f65-6d97-41dc-89dd-5fe2e8a3c629)

## 🌟 Description

1. Absence System Interaction:
    * The EmployeeManager API requests absence data for the payroll period.
    * The Absence System responds with the relevant absence data, which is factored into the payroll calculations.

2. Payroll Calculation:
    * Absences are considered when calculating the payroll to ensure accurate payments.
    * Adjusted payroll records are stored in the database.

3. Banking System Interaction:
    * Payment instructions are sent to the Banking System for processing employee deposits.
    * The Banking System confirms successful payment processing.

## 💡 Key Points

* The diagram highlights how external dependencies, such as absence and banking systems, integrate with the API.
* Ensures accurate payroll calculations by considering employee absences.
* Automates payment processing, reducing the chance of human error.
