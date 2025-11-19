📦 User Management Microservices (Spring Boot + Kafka + PostgreSQL)

This project consists of two Spring Boot microservices that work together to manage users and track all user-related events.
It includes full Docker support, Kafka integration, Swagger API documentation, Flyway migrations, logging, global exception handling, and unit tests.

🏗️ Architecture Overview
1️⃣ User Management Service (Main API Service)

Handles all user CRUD operations:

✔ Create user
✔ Update user
✔ Delete user
✔ Get user by ID
✔ Get users paginated

Each action publishes an event to Kafka:

user.created

user.updated

user.deleted

2️⃣ User DB Write Service (Event Storage Service)

Consumes Kafka events and stores them in user_events table:

✔ Stores USER_CREATED events
✔ Stores USER_UPDATED events
✔ Stores USER_DELETED events
✔ Provides paginated queries of all events
✔ Fetch events filtered by user ID

🧰 Technologies Used
Feature	Used
Spring Boot	✔
Spring Kafka	✔
PostgreSQL	✔
Docker + Docker Compose	✔
Flyway (DB migrations)	✔
Lombok	✔
Spring Validation	✔
Swagger / OpenAPI	✔
Unit Tests (JUnit + Mockito)	✔
Global Exception Handling	✔
Logging (SLF4J)	✔
🚀 Running the Project (Recommended: Docker Compose)

The entire system is designed to run with one command:

docker-compose up --build

Docker services included:

Kafka + Zookeeper

PostgreSQL

User Management Service

User DB Write Service

📘 API Documentation (Swagger)

After the system starts, you can access Swagger UI:

User Management Service
http://localhost:<port>/swagger-ui/index.html

User DB Write Service
http://localhost:<port>/swagger-ui/index.html


(Ports depend on your service configuration inside docker-compose.)

🗄️ Database

Both microservices use PostgreSQL, and Flyway automatically runs all migrations at startup.

Main DB Tables:

users

user_events

🔄 Kafka Topics

The system uses three topics:

Topic Name	Producer	Consumer
user.created	User Management Service	User DB Write Service
user.updated	User Management Service	User DB Write Service
user.deleted	User Management Service	User DB Write Service
🧪 Unit Tests

The project includes:

Service-level unit tests

Repository mocks

Event storage logic tests

Run tests:

./gradlew test

📚 Project Structure
project/
│── user-management-service/
│── user-db-write-service/
│── docker-compose.yml
│── README.md
│── ...

🟦 User Management Endpoints (Examples)
Create User
POST /api/v1/users

Update User
PUT /api/v1/users/{id}

Delete User
DELETE /api/v1/users/{id}

Get Users (Paginated)
GET /api/v1/users?page=0&size=10

🟥 User Events Service Endpoints
Get All Events
GET /api/v1/user-events

Get Events by User ID
GET /api/v1/user-events/user/{userId}

📌 Notes for Reviewers / Testers

Both microservices require Kafka → must run via Docker Compose

Swagger is enabled on both services

Global exception handler returns structured API errors

Kafka event consumer converts incoming event types to a single UserEvent entity

All events have versioning, timestamps, and metadata stored

Logging is enabled for event publishing and consumption