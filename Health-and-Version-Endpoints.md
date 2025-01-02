These endpoints provide basic system status and version information for the Employee Manager API.

## 🔵 Health Check

**Endpoint**: _GET_ `/api/health`

**Description**: Verifies the API's availability and basic functionality.

**Example Response:**

```
{
  "status": "Healthy",
  "totalTimeTaken": "0.364198",
  "entities": [
    {
      "alias": "postgres db",
      "status": "Healthy",
      "timeTaken": "0.005761"
    },
    {
      "alias": "external service",
      "status": "Healthy",
      "timeTaken": "0.358115"
    }
  ]
}
```
---
## 🔵 API Version

**Endpoint**: _GET_ `/api/version`

**Description**: Retrieves the current version of the API.

**Example Response:**
```
{
  "version": "1.0.0",
  "description": "Employee Manager API",
  "release_date": "2024-12-30"
}
```
---

## Performance Monitoring with @measure_time ⏱️

The Employee Manager API includes a custom @measure_time decorator applied to employee-related routes. This feature measures the execution time of queries, helping identify performance bottlenecks and optimize database interactions.

## 🔧 How It Works

The @measure_time decorator:

1. Tracks the start and end time of the decorated function.
2. Calculates the total execution time in milliseconds.
3. Logs the result to the console or a monitoring tool for analysis.

## 📋 Applied Endpoints

The @measure_time decorator is used in the following Employees endpoints:
```
    GET /api/employees/ (List Employees)
    POST /api/employees/ (Create Employee)
    PUT /api/employees/{employee_id} (Update Employee)
    DELETE /api/employees/{employee_id} (Delete Employee)
    POST /api/employees/{employee_id}/positions (Add Positions)
    DELETE /api/employees/{employee_id}/positions (Remove Positions)
```

## 🌟 Benefits

1. Diagnosing Slow Queries:
    * Identify specific operations or filters that may be slowing down the API.
    * Example: A slow query when listing employees with multiple filters.

2. Optimization:
    * Use the data collected to optimize database queries, indexes, or application logic.
    * Example: Improving performance by adding indexes to frequently queried columns like employee_id.

3. Monitoring and Alerts:
    * Integrate the logs into a monitoring tool (e.g., Grafana, ELK stack) to alert if a query exceeds acceptable time limits.