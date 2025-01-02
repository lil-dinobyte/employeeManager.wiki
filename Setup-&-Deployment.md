This section provides a detailed guide to setting up and deploying the Employee Manager API. Whether you're running it locally for development or deploying it in a production environment, follow these steps for a seamless experience.

## 🛠️ Prerequisites

Before starting, ensure the following are installed on your system:

* Python: Version 3.9 or later.
* PostgreSQL: A running instance with access credentials.
* Docker & Docker Compose (optional but recommended): For containerized environments.

## 🐋 Dockerized Setup

1. Clone the Repository

Start by cloning the project repository:
```
git clone https://github.com/Shiel000/employeeManager
cd employeeManager
```

2. Build the Docker Image

Build the containers for the application and the database:
```
docker-compose build
```

3. Start the Containers

Launch the application and PostgreSQL containers:

```
docker-compose build
```

4. Seed the Database (Optional)

To populate the database with dummy data:

1. Access the endpoint _POST_ `/api/populate/seed-data.`
2. Send a request to generate test data, which includes employees, positions, and payroll records.


## 🔧 Configure Ports (Optional)

By default, the API is configured to run on port 8001. If this port is already in use, you can update the `Dockerfile` and `docker-compose.yml` to use a different port:

**In the Dockerfile:**

Change the line:
```
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8001", "--reload"]
```
Replace 8001 with your desired port.

**In the docker-compose.yml:**

Change the line:
```
ports:
  - "8001:8001"
```
Replace the first 8001 with the port you want to expose externally.