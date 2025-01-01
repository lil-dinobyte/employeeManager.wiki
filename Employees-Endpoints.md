This section explains how to manage employees, their positions, and related historical data using the available endpoints. Employees can have multiple positions, and maintaining a history of these assignments is a priority.

## 🟢 Create Employee

**Endpoint**: _POST_ `/api/employees/`

**Description**: Creates a new employee with basic information and their initial positions.

Request Body:

```{
  "document": "39098765",
  "entry_date": "2024-12-24",
  "name": "Jane",
  "positions": [
    1,
    2
  ],
  "surname": "Doe"
}
```

**Rules:**

* Associates the employee with the specified positions.
* Automatically records the start date for each position in the **EmployeePosition** table.
---
## 🔵 Get All Employees

**Endpoint**: _GET_ `/api/employees/`

**Description**: Retrieves a paginated list of employees with optional filters.

**Query Parameters:**

**Filters:**
* include_positions (boolean, optional): Includes the employee's current positions in the response if set to true.
* name (string, optional): Filters employees by name.
* surname (string, optional): Filters employees by surname.
* position (integer, optional): Filters employees who currently hold a specific position.

*Pagination:**

* page (integer, optional, default: 1): Specifies the page number to retrieve.
* size (integer, optional, default: 50): Specifies the number of items per page.
---
## 🔵 Get Single Employee

**Endpoint**: _GET_ `/api/employees/{employee_id}`

**Description**: Retrieves details of a specific employee by their ID.

---
## 🟠 Update Employee

**Endpoint**: _PUT_ `/api/employees/{employee_id}`

**Description**: Updates an employee's name or surname.

**Request Body:**
```
{
  "name": "John",
  "surname": "Smith"
}
```
---
## 🟢 Add Positions to Employee

**Endpoint**: _POST_ `/api/employees/{employee_id}/positions`

**Description**: Adds positions to an employee.

**Request Body:**
```
{
  "positions": [3]
}
```

**Rules**:

* An employee cannot have more than 3 active positions simultaneously.
* Positions are added with a start date recorded in the EmployeePosition table.
---
## 🔴 Remove Positions from Employee

**Endpoint:** _DELETE_ `/api/employees/{employee_id}/positions`

**Description:** Removes positions from an employee.

**Request Body:**
```
{
  "positions": [1]
}
```
**Rules**:
* A position can only be removed if it has an end date.
---

## 🔴 Delete Employee

**Endpoint**: _DELETE_ `/api/employees/{employee_id}`

**Description**: Deletes an employee and all related records.

**Rules**:

* The employee must first be unlinked from all positions.
* All associated payroll records are deleted.
* The employee is then removed from the database
---
## 🔵 Get Employee Position History

**Endpoint**: _GET_ `/api/employees/positions/history`

**Description**: Retrieves the historical position assignments for an employee.

**Query Parameters:**

* **employee_id** (integer, optional): Filter by the employee's database ID.
* **employee_number** (integer, optional): Filter by the employee's unique number (e.g., their "legajo").
* **Note**: If both employee_id and employee_number are provided, employee_id takes precedence.


## 🌟 Design Philosophy

1. Employee-Position Relationship:
    * The EmployeePosition table tracks the many-to-many relationship between employees and positions.
    * Historical tracking is prioritized, with columns for start and end dates of each assignment.
2. Position Rules:
    * An employee must always have at least one active position.
    * A maximum of three active positions is allowed per employee at any given time.
3. Deletion Rules:
    * To delete an employee, they must first be unlinked from all positions and payrolls.








