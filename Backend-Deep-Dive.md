# **Backend Deep Dive**
This section provides a detailed look into the structure and key concepts of the Spring Boot backend application.

Project Structure

The backend follows a standard layered architecture pattern to separate concerns.

`src/main/java/com/PGmitra/app/`

`├── controller/         # Handles incoming HTTP requests and API endpoints`

`├── dto/                # Data Transfer Objects - defines the shape of API data`

`├── entity/             # JPA entities that map to database tables`

`├── exception/          # Custom exception classes for error handling`

`├── repository/         # Spring Data JPA repositories for database access`

`├── security/           # JWT configuration, user details service, and security filters`

`├── service/            # Contains the core business logic`

`└── scheduler/          # Houses scheduled tasks (e.g., sending payment reminders)`

## Key Modules

### Security (/security)

**Authentication**: Implemented using JWT (JSON Web Tokens). When a user logs in, the server generates an access token and a refresh token. The access token is sent with subsequent API requests to authenticate the user.

**Authorization**: Handled by Spring Security. Endpoints are protected based on user roles (ROLE_OWNER, ROLE_TENANT), ensuring that users can only access the resources they are permitted to.

### Database Layer (/entity, /repository)

**Entities**: Plain Old Java Objects (POJOs) annotated with @Entity. Each class maps to a table in the PostgreSQL database (e.g., Owner, Tenant, Room, Payment).

**Repositories**: Interfaces that extend JpaRepository. They provide out-of-the-box CRUD (Create, Read, Update, Delete) operations and the ability to define custom database queries.

### Service Layer (/service)

This is where the main business logic resides. Services are called by controllers. For example, a TenantService might have methods like assignRoomToTenant() or getTenantPaymentHistory(). This layer keeps the controllers thin and focused on handling HTTP traffic.

### API Layer (/controller, /dto)

**Controllers**: Classes annotated with @RestController. They define the API endpoints (e.g., GET /api/rooms, POST /api/tenants). They receive requests, call the appropriate service methods, and return responses.

**DTOs (Data Transfer Objects)**: These objects define the structure of the data sent to and from the API. Using DTOs prevents exposing internal database entities directly and allows for tailored API responses.

### Scheduled Jobs (/scheduler)
The ReminderScheduler is a scheduled task that runs automatically at a predefined time (e.g., daily at 9 AM). It queries the database for tenants with due or overdue payments and uses the Spring Mail service to send them email reminders.

### Error Handling (/exception)
The application uses a set of custom exceptions (ResourceNotFoundException, RoomCapacityFull, etc.) to handle specific error scenarios.
A global exception handler (@ControllerAdvice) catches these exceptions and translates them into structured JSON error responses with appropriate HTTP status codes (e.g., 404 Not Found, 409 Conflict).