This section explains how to manage job positions and their details using the available endpoints. Each endpoint has specific rules and behaviors based on real-world scenarios, ensuring consistency and flexibility.
## 🟢 Create Position

**Endpoint**: _POST_ `/api/positions/`

**Description**: Creates a new job position along with its initial salary details.

**Request Body**:

```
{
  "description": "Manager",
  "detail": {
    "salary": 20000,
    "start_date": "2024-10-24"
  }
}
```

Rules:
* Automatically creates the associated PositionDetail.
* The detail.start_date marks when the salary becomes effective.
---
## 🔵 Get All Positions

**Endpoint**: _GET_ `/api/positions/`

**Description**: Retrieves a list of all job positions, including their current status (active/inactive).

**Query Parameters:**

**Filters**:
* start_date (string, optional): Filters positions where the associated salary details have a start date greater than or equal to the provided value.
* salary_min (number, optional): Filters positions with a minimum salary greater than or equal to the specified value.
* salary_max (number, optional): Filters positions with a maximum salary less than or equal to the specified value.
* active (boolean, optional): Filters positions based on their active status (true for active, false for inactive).

**Pagination**:
* page (integer, optional, default: 1): Specifies the page number to retrieve. Must be greater than or equal to 1.
* size (integer, optional, default: 50): Specifies the number of items per page. Must be between 1 and 100.

**Example Request**

Request URL:
```
GET /api/positions/?start_date=2024-01-01&salary_min=15000&salary_max=30000&active=true&page=1&size=20
```
**Description**:

* Retrieves active positions with a salary between 15,000 and 30,000, starting on or after 2024-01-01.
* Limits the response to the first page with 20 results per page.
---
## 🔵 Get Single Position

**Endpoint**: _GET_ `/api/positions/{position_id}`

**Description**: Retrieves details of a specific position by its ID.

---
## 🟠 Edit Position Salary

**Endpoint**: _PUT_ `/api/positions/{position_id}/edit`

**Description**: Updates the salary for a position by creating a new salary record in **PositionDetail**.

**Request Body:**

```
{
  "salary": 25000
}
```
*Rules*:

* Only the salary is updated; the position's core attributes remain unchanged.
* Maintains a full history of salary adjustments.
---
## 🔴 Deactivate Position

**Endpoint**: _DELETE_ `/api/positions/{position_id}/deactivate`

**Description**: Deactivates a position, making it unavailable for new assignments.

**Rules**:
* Positions can be reactivated later if needed.
---
## 🟠 Activate Position

**Endpoint**: **PUT** `/api/positions/{position_id}/activate`

**Description**: Reactivates a previously deactivated position.

---
## 🔴 Delete Position

**Endpoint**: _DELETE_ `/api/positions/{position_id}`

**Description**: Deletes a position permanently.

**Rules**:

* A position must be deactivated before deletion.
* All employees must be unlinked from the position.
* Deleting a position also removes all associated salary details.

## 🌟 Design Philosophy

**Position Deletion:**
* Positions are generally not deleted, as they may be reused in the future. Instead, deactivation is preferred.
* Deletion is only allowed after deactivating the position and unlinking all employees.

**PositionDetails:**
* Positions remain static entities, while their salary details are adjusted over time using the PositionDetail table.
* This approach avoids redundant position creation and simplifies salary management.
