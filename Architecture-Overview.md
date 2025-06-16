# **Architecture Overview**

PGMitra is a full-stack web application with a classic client-server architecture. It decouples the frontend user interface from the backend business logic, communicating between them via a RESTful API.
## High-Level Diagram
`+-------------+      +--------------------+      +-------------------------+      +-------------------+`
`|    User     | <--> | Browser (Client)   | <--> |   API Server (Backend)  | <--> |     Database      |`
`| (Owner/Tenant)|      | (React.js)         |      | (Spring Boot)           |      |   (PostgreSQL)    |`
`+-------------+      +--------------------+      +-------------------------+      +-------------------+`
                          `|                                     |`
                          `| (HTTP/S Requests)                   | (JDBC)`
                          `|                                     |`
                          `+-------------------------------------+`
                                `(JSON Payload)`


## Technology Stack
### Frontend (PGMitraFrontend)

**Technology**	**Purpose**

**React.js**	        Core framework for building the UI.

**React Router DOM**	For client-side routing and navigation.

**CSS**	                A utility-first CSS framework for styling.

**Lucide React**	A library for clean and simple icons.

**Create React App**	Project scaffolding and build tooling.

### Backend (PGMitraBackend)

**Technology	Purpose**

**Java 21**	        Core programming language.

**Spring Boot 3.x**	Framework for building the REST API.

**Spring Security**	For authentication and authorization (JWT-based).

**Spring Data JPA**	For database interaction and ORM.

**PostgreSQL**	        The relational database management system.

**jjwt**	        Java library for creating and parsing JWTs.

**Spring Mail**	        For sending automated emails (e.g., reminders).

**Apache Maven**	Build automation and dependency management tool.

