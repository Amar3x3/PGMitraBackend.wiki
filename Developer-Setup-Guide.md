#**Developer Setup Guide**
This guide provides step-by-step instructions to set up the PGMitra project for local development.
## Prerequisites
Ensure you have the following software installed on your machine:
* **Node.js**: v16 or later
* **npm or Yarn**: Package manager for Node.js
* **Git**: Version control system
* **JDK**: Java 21 or higher
* **PostgreSQL**: Database server
* **Apache Maven**: v3.x or higher (optional, as you can use the Maven Wrapper mvnw)

## Step 1: Clone Repositories

Clone both the frontend and backend repositories into a common directory.

`git clone https://github.com/your-username/PGMitraFrontend.git`
`git clone https://github.com/your-username/PGMitraBackend.git`


## Step 2: Backend Setup (PGMitraBackend)

**Create the Database:**
Open your PostgreSQL client (e.g., psql or pgAdmin) and create a new database.

CREATE DATABASE pgmitra;

**Configure Environment:**
Navigate to PGMitraBackend/ and open the src/main/resources/application.properties file. Update the database and email settings with your local configuration.

`# PostgreSQL Configuration`
`spring.datasource.url=jdbc:postgresql://localhost:5432/pgmitra`
`spring.datasource.username=YOUR_POSTGRES_USERNAME`
`spring.datasource.password=YOUR_POSTGRES_PASSWORD`
`spring.jpa.hibernate.ddl-auto=update`

`# JWT Secret Key (change this to a long, random string)`
`app.jwt.secret=your-super-secret-key-for-jwt-token-generation`

`# Email Configuration (for password resets, notifications)`
`spring.mail.host=smtp.gmail.com`
`spring.mail.port=587`
`spring.mail.username=your-email@gmail.com`
`spring.mail.password=YOUR_GMAIL_APP_PASSWORD # Important: Use an App Password, not your regular password`
`spring.mail.properties.mail.smtp.auth=true`
`spring.mail.properties.mail.smtp.starttls.enable=true`

**Build and Run the Backend:**
Open a terminal in the PGMitraBackend root directory.
`# Build the project using the Maven Wrapper`
`./mvnw clean install`

`# Run the Spring Boot application`
`./mvnw spring-boot:run`

The backend server will start on http://localhost:1234.

## Step 3: Frontend Setup (PGMitraFrontend)
**Install Dependencies:**
Open a new terminal in the PGMitraFrontend root directory.
`# Using npm`
`npm install`

`# Or using Yarn`
`yarn install`
`Use code with caution.`
`Bash`
`Run the Frontend:`

In the same terminal:
`# Using npm`
`npm start`

`# Or using Yarn`
`yarn start`

The React development server will start, and your browser should automatically open to http://localhost:3000.

Step 4: Verification
Your Backend API should be running at http://localhost:1234.
Your Frontend Application should be accessible at http://localhost:3000.
The frontend is configured to make API calls to the backend. You can now register a new user or use the test credentials to log in and explore the application.

