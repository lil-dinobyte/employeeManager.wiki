This section covers the endpoints for managing payrolls, including generating payments, creating backups, restoring old records, and generating reports. The design is inspired by real-world payroll practices to ensure data consistency and scalability.

## 🟢 Create Payroll

**Endpoint**: _POST_ `/api/payrolls/`

**Description**: Processes payroll for one or all employees, depending on the parameters provided. This endpoint calculates and stores payroll records based on the provided period.

**Request Body:**

```
{
  "period": "2024-12", 
  "employee_id": 1
}
```
**Explanation**:
* period (string, required): The payroll period in YYYY-MM format.
* employee_id (integer, optional): The ID of the employee to process payroll for. If omitted, payroll is calculated for all employees.

**Rules**:

1. Period Requirement:
    * The period field is mandatory. It defines the payroll period being processed.
    * If a payroll record for the same period already exists, it will be overwritten.

2. Employee-Specific Processing:
    * If an employee_id is provided, payroll is calculated only for that specific employee.
    * If no employee_id is provided, payroll is calculated for all employees in the system.

3. Overwriting Records:
    * Payrolls cannot be edited; instead, they are replaced entirely for the specified period. This ensures consistency with real-world payroll practices.

4. Calculation Logic:
    * Includes all active positions for the employee.
    * Factors in seniority bonuses (if applicable).
    * Ignores inactive positions or positions with an end date before the period.
---
## 🟢 List Payrolls

****Endpoint****: __GET__ `/api/payrolls/`

****Description****: Retrieves a paginated list of payroll records with optional filters.

**Query Parameters:**

* employee_id (integer, optional): Filters payrolls for a specific employee.
* start_date (string, optional): Filters payrolls starting from this date.
* end_date (string, optional): Filters payrolls up to this date.
* position_id (integer, optional): Filters payrolls by a specific position.
* Pagination:
    * page (integer, optional, default: 1): Specifies the page number to retrieve.
    * size (integer, optional, default: 50): Specifies the number of items per page.
---
        
## 🔵 Get Single Payroll

**Endpoint**: _GET_ `/api/payrolls/{payroll_id}`

**Description**: Retrieves details of a specific payroll record by its ID.

---

## 🟠 Backup Payrolls

**Endpoint**: _GET_ `/api/payrolls/operations/backup`

**Description**: Creates a backup of payroll records for a given date range, optionally filtering by employee. The backup is generated in CSV format.

**Query Parameters:**

* start_date (string, required): Starting date for the backup range.
* end_date (string, required): Ending date for the backup range.
* employee_id (integer, optional): Filters backup to a specific employee.
---

## 🔴 Delete Payrolls

**Endpoint**: _DELETE_ `/api/payrolls/operations/delete`

**Description**: Deletes payroll records within a specified date range, optionally filtering by employee.

**Query Parameters:**

* start_date (string, required): Starting date for the deletion range.
* end_date (string, required): Ending date for the deletion range.
* employee_id (integer, optional): Deletes payrolls for a specific employee if provided.

Rules:

* Ensure payrolls are backed up before deletion to prevent data loss.
---

## 🟢 Upload Payrolls

**Endpoint**: _POST_ `/api/payrolls/operations/upload`

**Description**: Restores payroll records from a previously created backup (CSV file).

**Request Body**:

* File upload: A valid backup file in CSV format.
* Optional override parameter to overwrite existing records if conflicts occur.
---

## 🔵 Generate Payroll Report

**Endpoint**: _GET_ `/api/payrolls/operations/reports`

**Description**: Generates a detailed report of payrolls with the following columns:

* Position: The position name.
* Total Liquidated: The total amount paid for each position.
* Average per Employee: The average payroll amount per employee in the position.
* Total Employees: The number of employees in each position.
* Percentage of Total: The contribution of each position to the total payroll.

**Requirements**:

* The database must be populated with payroll records to generate the report.


## 🌟 Design Philosophy

Editing Payrolls:
* Payroll records cannot be edited directly. If a correction is needed, the record is overwritten with a new one for the same period.

Backups and Restoration:
* Ensures historical payrolls can be archived and restored efficiently.
* CSV backups provide flexibility for external processing or storage.

Reports:
* Reports are designed to provide high-level insights into payroll distribution and trends, aiding in decision-making.


