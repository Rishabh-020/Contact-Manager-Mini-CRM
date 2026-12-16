# Contact Manager – Mini CRM
# Technical Documentation

## 1. Introduction

### 1.1 Project Overview

Contact Manager Mini CRM is a full-stack web application developed to simplify contact management and customer relationship tracking.

The application allows users to maintain contact records, organize contacts into custom lists, schedule follow-up activities, and track communication history. It provides a centralized dashboard that helps users monitor their contact management activities.

The system is developed using React.js for the frontend, Node.js and Express.js for backend services, and MongoDB for database management.

### 1.2 Background

Managing contact information manually becomes difficult when the number of contacts increases. Traditional methods such as spreadsheets and physical records provide limited capabilities for tracking communication, managing follow-ups, and organizing contacts.

A Customer Relationship Management system provides a structured solution by maintaining contact information and recording interactions in a centralized environment.

This project applies full-stack development concepts to create a lightweight CRM application with integrated contact management and activity tracking.

### 1.3 Problem Statement

The primary problem addressed by this project is the difficulty of maintaining and organizing contact information while tracking communication activities and future follow-ups.

The proposed system aims to:

- Centralize contact information.
- Simplify contact creation and management.
- Organize contacts using custom lists and tags.
- Maintain communication history.
- Schedule and monitor follow-up activities.
- Provide meaningful contact statistics through a dashboard.
- Support CSV-based contact data import and export.

## 2. Objectives

The main objectives are:

1. Develop a user-friendly contact management platform.
2. Implement secure user authentication using JWT.
3. Provide CRUD operations for contact records.
4. Implement custom contact lists and categorization.
5. Develop a follow-up scheduling mechanism.
6. Maintain interaction history for individual contacts.
7. Integrate MongoDB for persistent data storage.
8. Develop RESTful APIs for frontend-backend communication.
9. Implement validation and centralized error handling.

## 3. Software and Hardware Requirements

### 3.1 Software Requirements

| Component | Technology |
|---|---|
| Operating System | Windows / Linux / macOS |
| Frontend | React.js |
| Programming Language | JavaScript |
| Backend Runtime | Node.js |
| Backend Framework | Express.js |
| Database | MongoDB |
| ODM | Mongoose |
| Authentication | JWT |
| Password Hashing | bcryptjs |
| Frontend Build Tool | Vite |
| Code Editor | Visual Studio Code |
| Version Control | Git and GitHub |

### 3.2 Hardware Requirements

The application can run on a standard development computer.

Recommended configuration:

- Processor: Dual-core or higher.
- RAM: 8 GB or higher.
- Storage: Sufficient space for project dependencies and database files.
- Internet: Required for online package installation and MongoDB Atlas connectivity.

### 3.3 Development Environment

The project uses a separate frontend and backend structure.

The frontend runs on Vite's development server, while the backend runs on an Express server.

The frontend communicates with the backend through HTTP requests to REST API endpoints.

## 4. System Architecture

### 4.1 Architecture Overview

The application follows a three-layer logical architecture:

**1. Presentation Layer**

Developed using React.js. It provides the user interface for authentication, contact management, follow-ups, custom lists, and dashboard analytics.

**2. Application Layer**

Developed using Node.js and Express.js. It handles incoming requests, authentication, input validation, business logic, and API responses.

**3. Data Layer**

MongoDB stores user information, contacts, lists, follow-up tasks, and interaction records. Mongoose manages database schemas and communication with MongoDB.

### 4.2 Request-Response Workflow

1. The user interacts with the React frontend.
2. The frontend sends an HTTP request to the backend.
3. Express routes identify the requested resource.
4. Authentication middleware verifies the JWT token when required.
5. Validators check incoming request data.
6. Controllers process requests and communicate with service modules.
7. Services execute business logic and database operations through Mongoose.
8. The backend returns a JSON response.
9. React updates the interface based on the response.

### 4.3 Architecture Diagram

```text
              USER
                |
                v
       REACT FRONTEND
       (Vite + React)
                |
                v
          API REQUEST
                |
                v
       EXPRESS.JS SERVER
                |
       +--------+--------+
       |        |        |
       v        v        v
   Middleware Validators Controllers
       |                 |
       +--------+--------+
                |
                v
        SERVICE LAYER
                |
                v
          MONGOOSE ODM
                |
                v
          MONGODB
                |
                v
         JSON RESPONSE
                |
                v
        REACT FRONTEND
```

## 5. Project Structure and Module Description

### 5.1 Frontend Structure

The frontend is located inside the `client` directory.

| Directory | Responsibility |
|---|---|
| `api/` | API request functions for different modules |
| `auth/` | Authentication context and user state |
| `components/` | Reusable UI components |
| `context/` | Shared contact state management |
| `features/auth/` | Login and registration |
| `features/contacts/` | Contact CRUD, details, and deleted contacts |
| `features/dashboard/` | Dashboard and settings |
| `features/followups/` | Follow-up management |
| `features/lists/` | CSV import functionality |
| `layouts/` | Public and authenticated application layouts |
| `pages/` | Home, About, Contact, and Lists pages |
| `routes/` | Application routing and route protection |

### 5.2 Backend Structure

The backend is located inside the `server` directory.

| Directory | Responsibility |
|---|---|
| `config/` | Database configuration |
| `controllers/` | Request and response handling |
| `middleware/` | Authentication, logging, and error handling |
| `models/` | MongoDB data schemas |
| `routes/` | REST API endpoint definitions |
| `services/` | Business logic and database operations |
| `utils/` | Reusable helper functions |
| `validators/` | Request data validation |

### 5.3 Backend Architecture Pattern

The backend separates responsibilities into different modules:

- **Routes:** Define API endpoints and HTTP methods.
- **Middleware:** Perform authentication, request logging, and error handling.
- **Validators:** Validate incoming request data.
- **Controllers:** Handle HTTP requests and responses.
- **Services:** Execute business logic.
- **Models:** Define database schemas using Mongoose.

This modular structure improves maintainability, readability, and separation of concerns.

## 6. Database Analysis, Design and Implementation

### 6.1 Database Overview

MongoDB is used as the primary database because it supports flexible document-based storage.

Mongoose is used as an Object Data Modeling (ODM) library to define schemas, validate records, and interact with the database.

### 6.2 Database Collections

The application contains five primary data models.

#### A. User Collection

Stores registered user information.

| Field | Description |
|---|---|
| `_id` | Unique user identifier |
| `name` | User's name |
| `email` | Unique email address |
| `passwordHash` | Hashed password |
| `isAdmin` | Administrator status |
| `role` | User role |
| `createdAt` | Record creation timestamp |
| `updatedAt` | Last update timestamp |

#### B. Contact Collection

Stores individual contact information.

| Field | Description |
|---|---|
| `_id` | Unique contact identifier |
| `userId` | Owner of the contact |
| `firstName` | Contact's first name |
| `lastName` | Contact's last name |
| `email` | Email address |
| `phone` | Phone number |
| `company` | Organization |
| `designation` | Professional designation |
| `tags` | Contact categories |
| `notes` | Additional information |
| `photoUrl` | Contact image URL |
| `isFavorite` | Favorite status |
| `isDeleted` | Soft-delete status |
| `deletedAt` | Deletion timestamp |
| `followUpDate` | Follow-up date |

#### C. ContactList Collection

Stores custom contact lists.

| Field | Description |
|---|---|
| `_id` | Unique list identifier |
| `userId` | Owner of the list |
| `name` | List name |
| `description` | List description |
| `color` | List display color |
| `contactIds` | Associated contact identifiers |

#### D. FollowUp Collection

Stores follow-up tasks.

| Field | Description |
|---|---|
| `_id` | Unique follow-up identifier |
| `userId` | Task owner |
| `contactId` | Associated contact |
| `description` | Follow-up description |
| `dueDate` | Scheduled date |
| `priority` | Low, medium, or high |
| `status` | Pending or completed |
| `completedAt` | Completion timestamp |

#### E. Interaction Collection

Maintains communication history.

| Field | Description |
|---|---|
| `_id` | Unique interaction identifier |
| `userId` | Owner of the interaction |
| `contactId` | Associated contact |
| `type` | Call, email, meeting, or note |
| `title` | Interaction title |
| `note` | Interaction details |
| `date` | Interaction date |

### 6.3 Database Relationships

The application uses identifier-based relationships between collections.

- A user can maintain multiple contacts.
- A user can create multiple custom lists.
- A user can schedule multiple follow-up tasks.
- A contact can have multiple interaction records.
- A contact can belong to multiple custom lists.
- Each follow-up and interaction is associated with a contact and its owning user.

The models use `userId`, `contactId`, and `contactIds` fields to maintain these associations.

### 6.4 Database Indexing

Indexes are defined to improve query performance.

Examples include:

- User email uniqueness.
- Contact lookup by user and email.
- Contact lookup by user and phone.
- Contact filtering by deletion status and creation date.
- Follow-up lookup by user, status, and due date.
- Interaction lookup by user, contact, and date.

## 7. Functional Modules

### 7.1 Authentication Module

The authentication module provides:

- User registration.
- User login.
- Password hashing using bcryptjs.
- JWT token generation and verification.
- Protected routes.
- Current user information retrieval.

The JWT is passed through the Authorization header using the Bearer token format.

### 7.2 Contact Management Module

This module provides complete contact management functionality.

Operations include:

- Creating new contacts.
- Viewing contact records.
- Updating contact information.
- Deleting contacts.
- Restoring deleted contacts.
- Permanently deleting contacts.
- Marking contacts as favorites.
- Searching and filtering contact records.

Deleted contacts are handled using a soft-delete mechanism through `isDeleted` and `deletedAt`.

### 7.3 Custom Lists Module

This module allows users to organize contacts into custom groups.

Users can:

- Create lists.
- Update list details.
- Delete lists.
- Add contacts to lists.
- Remove contacts from lists.
- View lists associated with individual contacts.

### 7.4 Follow-up Management Module

The follow-up module helps users track future activities.

Features include:

- Creating follow-up tasks.
- Setting due dates.
- Assigning priorities.
- Updating follow-up information.
- Marking tasks as completed or pending.
- Deleting follow-up tasks.

### 7.5 Interaction Tracking Module

The interaction module maintains a history of communication with contacts.

Supported interaction types:

- Calls.
- Emails.
- Meetings.
- Notes.

This allows users to maintain a chronological record of their communication activities.

### 7.6 Dashboard Module

The dashboard provides an overview of CRM activities.

It includes:

- Total active contacts.
- Pending follow-ups.
- Completed follow-ups.
- Popular contact tags.
- Recent activities.

### 7.7 CSV Import and Export Module

The application provides functionality to import and export contact information using CSV files.

This makes it easier to transfer contact records between the application and external spreadsheet tools.

## 8. API Development and Integration

### 8.1 API Overview

The backend follows REST architectural principles.

The base URL for local development is:

`http://localhost:5000/api`

### 8.2 Authentication Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/auth/register` | Register a user |
| POST | `/auth/login` | Authenticate a user |
| GET | `/auth/me` | Retrieve current user information |

### 8.3 Contact Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/contacts` | Retrieve contacts |
| POST | `/contacts` | Create a contact |
| GET | `/contacts/:id` | Retrieve a contact |
| PUT | `/contacts/:id` | Update a contact |
| DELETE | `/contacts/:id` | Soft-delete a contact |
| PATCH | `/contacts/:id/restore` | Restore a contact |
| PATCH | `/contacts/:id/favorite` | Toggle favorite status |
| DELETE | `/contacts/:id/permanent` | Permanently delete a contact |
| GET | `/contacts/export` | Export contacts as CSV |
| POST | `/contacts/import` | Import contacts from CSV |
| POST | `/contacts/demo/reset` | Reset demo contact data |

Additional nested interaction endpoints:

| Method | Endpoint | Description |
|---|---|---|
| GET | `/contacts/:id/interactions` | Get contact interactions |
| POST | `/contacts/:id/interactions` | Create a contact interaction |

### 8.4 Lists Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/lists` | Retrieve all lists |
| POST | `/lists` | Create a list |
| GET | `/lists/:id` | Retrieve a specific list |
| PUT | `/lists/:id` | Update a list |
| DELETE | `/lists/:id` | Delete a list |
| GET | `/lists/contact/:contactId` | Get lists for a contact |
| POST | `/lists/:id/contacts` | Add contacts to a list |
| DELETE | `/lists/:id/contacts/:contactId` | Remove a contact from a list |

### 8.5 Follow-up Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/follow-ups` | Retrieve follow-ups |
| POST | `/follow-ups` | Create a follow-up |
| PUT | `/follow-ups/:id` | Update a follow-up |
| PATCH | `/follow-ups/:id/status` | Toggle completion status |
| DELETE | `/follow-ups/:id` | Delete a follow-up |

### 8.6 Interaction Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/interactions` | Retrieve interactions |
| GET | `/interactions/recent` | Retrieve recent interactions |
| GET | `/interactions/contact/:contactId` | Retrieve interactions by contact |
| POST | `/interactions` | Create an interaction |
| DELETE | `/interactions/:id` | Delete an interaction |

### 8.7 Dashboard and Health Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/dashboard/stats` | Retrieve dashboard statistics |
| GET | `/health` | Check API health |

All CRM endpoints other than the health check and public authentication endpoints require authentication.

## 9. Security and Validation

The application implements several security-related mechanisms:

1. **Password Hashing:** Passwords are hashed using bcryptjs before storage.
2. **JWT Authentication:** Tokens are verified using JWT middleware.
3. **Protected Routes:** Unauthorized users cannot access protected CRM endpoints.
4. **Request Validation:** Validators check incoming registration, contact, list, follow-up, interaction, and dashboard data.
5. **User Data Isolation:** Database operations use the authenticated user's identifier to scope records.
6. **Environment Configuration:** Sensitive configuration values are stored in environment variables.
7. **Centralized Error Handling:** Errors are processed through shared middleware.

## 10. Testing

### 10.1 Testing Methodology

The project includes a backend test suite located at:

`server/test_suite.js`

The suite checks several application modules and their operations.

### 10.2 Testing Areas

- Authentication service.
- Contact retrieval and management.
- Custom list operations.
- Follow-up creation and status updates.
- Interaction creation and retrieval.
- Dashboard statistics generation.
- Input validation.

### 10.3 API Testing

REST API endpoints can also be tested using Postman or another HTTP client.

Testing should include:

- Valid requests.
- Invalid input data.
- Missing authentication tokens.
- Unauthorized access.
- Database connectivity.
- CRUD operation verification.

Actual test results should be recorded after executing the test suite.

## 11. Limitations

The current implementation has the following scope limitations and areas for further improvement:

- No integrated email delivery system for follow-up reminders.
- No native calendar synchronization.
- Limited third-party service integrations.
- No dedicated automated CI/CD pipeline in the current repository.
- No dedicated distributed caching layer.
- Advanced enterprise-level role and permission management can be expanded.

## 12. Conclusion

Contact Manager Mini CRM demonstrates the development of a full-stack web-based contact management system using modern web technologies.

The project integrates frontend development, backend API development, database management, authentication, input validation, and modular software architecture.

It provides essential CRM functionalities, including contact management, custom lists, follow-up scheduling, interaction tracking, and dashboard analytics.

Through this project, practical knowledge of React.js, Node.js, Express.js, MongoDB, Mongoose, REST APIs, and JWT authentication is demonstrated.

The application provides a foundation for developing more advanced customer relationship management systems.

## 13. Future Scope

The application can be enhanced through the following improvements:

1. **Email Integration:** Send automated follow-up notifications and communication emails.
2. **Calendar Integration:** Synchronize follow-up tasks with external calendars.
3. **Advanced Analytics:** Introduce detailed reports and data visualization.
4. **Role-Based Access Control:** Implement granular permissions for different user roles.
5. **Cloud Deployment:** Deploy the application on cloud infrastructure.
6. **Caching:** Integrate Redis to improve response times.
7. **Scalability:** Introduce load balancing and optimized database queries.
8. **CI/CD:** Automate testing, building, and deployment.
9. **Monitoring:** Integrate centralized logging and application monitoring.
10. **Third-Party Integrations:** Connect with external business and communication tools.

## 14. Bibliography and References

1. React.js Documentation – https://react.dev/
2. Node.js Documentation – https://nodejs.org/docs/
3. Express.js Documentation – https://expressjs.com/
4. MongoDB Documentation – https://www.mongodb.com/docs/
5. Mongoose Documentation – https://mongoosejs.com/docs/
6. JSON Web Token Documentation – https://jwt.io/introduction
7. Vite Documentation – https://vite.dev/guide/
8. Git Documentation – https://git-scm.com/doc
9. MDN Web Docs – https://developer.mozilla.org/
10. Postman Learning Center – https://learning.postman.com/

