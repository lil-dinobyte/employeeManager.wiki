The Employee Manager API relies on a structured and scalable database design to manage employees, job positions, and payroll efficiently. This section provides a detailed explanation of the database schema, including the relationships between entities.

### :bar_chart: Entities and Relationships

The database consists of the following main entities:

:person_curly_hair: **Employees**:
* Represents individuals working in the organization.
* Includes personal details, such as name, document ID, and employment start date.

:office_worker: **EmployeePositions**:
* Represents the relationship between employees and their assigned positions.
* Tracks role assignments over time, including start and end dates.

:briefcase: **Positions**:
* Represents roles or job titles within the organization.
* Stores details about the position's description and status (active/inactive).

:page_facing_up: **PositionDetails**:
* Tracks salary changes for positions over time.
* Maintains historical records of salary adjustments.

:dollar:  **Payrolls**:
* Manages payroll data for employees.
* Tracks total amounts paid for specific periods and links them to employees.

## Detailed Schema
![imagen](https://github.com/user-attachments/assets/a0333018-e687-41b1-bbe0-ceba64bbc925)

## :key: Key Relationships

Positions and PositionDetails:
* Each position can have multiple salary details, allowing for tracking of salary changes over time.

Employees and EmployeePositions:
* Each employee can hold multiple positions, and their assignments are tracked with start and end dates.

Employees and Payrolls:
* Payroll entries are directly linked to employees and represent the total amount paid for a specific period.

---
# :star2:  Why This Design?

The database design is intentionally structured to prioritize historical accuracy and flexibility. In real-world scenarios, maintaining a history of changes is crucial for reference and analysis. Here’s the reasoning behind key design choices:

### :chart_with_upwards_trend: Historical Tracking

The EmployeePosition table allows for maintaining a complete history of each employee's roles. For example:

* If an employee changes positions or takes on multiple roles simultaneously, each change is recorded.
* This historical record ensures that role assignments are traceable over time, which is essential for auditing or analyzing career progressions.

### :link: Position and PositionDetails

In reality, positions are often stable entities that don't change frequently. However, salaries or monetary values associated with positions tend to vary over time. For instance:
* In Argentina (and many other places), salaries are frequently adjusted, often every three months.
* Recreating a position each time the salary changes would be inefficient and error-prone. Additionally, reassigning employees to a new position for every adjustment would introduce unnecessary complexity.

By keeping the Position table as a static header and using the PositionDetail table to track salary changes, the system:
* Preserves the integrity of the position itself.
* Simplifies salary adjustments, as only the detail changes.
* Provides a clear history of salary changes for reference or reporting.

### :pen: Example Use Case

Consider a scenario:
1. An employee is assigned to a position "Software Engineer."
2. Over time, the base salary for this position changes (e.g., due to inflation adjustments).
3. The Position remains constant, while the PositionDetail records each salary adjustment, ensuring a full historical record without disrupting the existing assignments.

This design approach saves time, reduces redundancy, and maintains a robust historical record for better decision-making and analysis.
