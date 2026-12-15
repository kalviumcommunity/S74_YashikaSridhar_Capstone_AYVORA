# AYVORA – High-Level Design (HLD)

**Project Name:** AYVORA  
**Document Type:** High-Level Design  
**Architecture:** Three-Tier Client-Server Architecture  
**Technology Stack:** MERN Stack

---

## 1. Introduction

This document describes the high-level architecture of AYVORA, a full-stack food ordering web application.

The system follows a client-server architecture with three major layers:

1. Presentation Layer – React.js frontend.
2. Application Layer – Node.js and Express.js backend.
3. Data Layer – MongoDB database.

These layers communicate through REST API requests.

## 2. System Architecture

AYVORA uses a modular architecture in which the frontend handles user interactions, the backend processes application logic, and the database stores application information.

### 2.1 Architecture Diagram

```mermaid
flowchart TD
    A[Customer / Admin] --> B[React.js Frontend]

    B --> C[Axios HTTP Client]

    C --> D[Express.js REST API]

    D --> E[Authentication and Authorization]
    D --> F[Application Modules]

    F --> G[Restaurant and Food]
    F --> H[Cart and Checkout]
    F --> I[Order Management]
    F --> J[Reviews]
    F --> K[Admin Management]

    E --> L[JWT Validation]
    G --> M[Mongoose ODM]
    H --> M
    I --> M
    J --> M
    K --> M

    M --> N[(MongoDB Database)]
```

## 3. Architectural Components

### 3.1 Presentation Layer – React.js

The frontend provides the user interface for customers and administrators.

Responsibilities:
- Display restaurant and food information.
- Handle user interactions.
- Manage cart-related interactions.
- Communicate with backend APIs using Axios.
- Display order and review information.
- Provide the administrative interface.

### 3.2 Application Layer – Node.js and Express.js

The backend handles application logic and API communication.

Responsibilities:
- Receive and process HTTP requests.
- Authenticate users.
- Validate authorized operations.
- Process food-related requests.
- Handle cart and checkout workflows.
- Manage order and review operations.
- Communicate with MongoDB.

### 3.3 Data Layer – MongoDB

MongoDB stores application data.

The database supports information associated with:
- Users.
- Restaurants.
- Food items.
- Orders.
- Reviews.

Mongoose is used as the Object Data Modeling (ODM) library for MongoDB interactions.

## 4. Technology Architecture

| Component | Technology | Purpose |
|---|---|---|
| User Interface | React.js | Frontend rendering |
| HTTP Client | Axios | API communication |
| Runtime | Node.js | Backend execution |
| Web Framework | Express.js | API routing and middleware |
| Database | MongoDB | Data persistence |
| ODM | Mongoose | Database modeling |
| Authentication | JWT | Token-based authentication |
| API Testing | Postman | API testing |
| UI Design | Figma | Interface design |

## 5. Major System Modules

### 5.1 User Authentication Module
- Handles user login and authentication.
- Uses JWT for token-based authentication.
- Supports customer and administrator roles.
- Protects authorized application operations.

### 5.2 Restaurant and Food Module
- Provides restaurant and food information.
- Retrieves food data through backend APIs.
- Uses MongoDB for persistent storage.

### 5.3 Cart and Checkout Module
- Handles customer food selections.
- Supports cart management.
- Connects the selected items with the implemented checkout workflow.

### 5.4 Order Management Module
- Handles order-related information.
- Supports customer order history.
- Retrieves relevant order information.

### 5.5 Review Module
- Supports customer feedback submission.
- Stores review-related information.

### 5.6 Admin Module
- Provides administrator access.
- Supports food-related management operations.
- Displays administrative information through the dashboard.

## 6. Authentication and Authorization Architecture

AYVORA uses JWT-based authentication.

General workflow:

```mermaid
sequenceDiagram
    actor User
    participant UI as React Frontend
    participant API as Express Backend
    participant DB as MongoDB

    User->>UI: Enter login details
    UI->>API: Send authentication request
    API->>DB: Verify user information
    DB-->>API: Return user information
    API-->>UI: Return authentication response and JWT
    UI->>API: Request protected resource with token
    API->>API: Validate JWT and permissions
    API-->>UI: Return authorized response
```

The backend validates the authentication token before allowing access to protected resources. Administrative operations require appropriate role authorization.

## 7. Data Architecture

The database contains logical data groups for the major application modules.

| Data Entity | Purpose |
|---|---|
| User | Stores user and authentication-related information |
| Restaurant | Stores restaurant information |
| Food | Stores food menu information |
| Order | Stores customer order information |
| Review | Stores customer feedback |

The exact collection names, schema fields and relationship implementation should follow the existing Mongoose models.

## 8. API Communication Architecture

The React frontend communicates with the Express backend through HTTP requests using Axios.

The backend exposes REST API routes.

Known API routes in the project include:

- `/api/foods` – Food-related API.
- `/api/user` – User-related API.

Other module operations are handled through the application's existing backend routes.

General request flow:

1. React component initiates an API request.
2. Axios sends the HTTP request.
3. Express receives the request.
4. Middleware performs applicable authentication and validation.
5. Application logic processes the request.
6. Mongoose interacts with MongoDB when required.
7. Backend returns a response.
8. React updates the user interface.

## 9. Security Architecture

The application uses the following security mechanisms:

- JWT-based user authentication.
- Role-based access control for customers and administrators.
- Protected backend operations.
- Backend-side validation of authenticated requests.
- Controlled access to administrative functionality.

## 10. Deployment Architecture

AYVORA is developed as a separate frontend and backend application.

The frontend communicates with the backend through configured API endpoints. The backend connects to MongoDB for persistent storage.

The architecture supports independent deployment of frontend and backend components.

## 11. Design Considerations

- Modular separation of frontend and backend responsibilities.
- Reusable frontend components.
- Centralized backend API handling.
- Structured database models using Mongoose.
- Authentication and role-based authorization.
- Maintainable API communication.

## 12. Conclusion

AYVORA follows a three-tier client-server architecture using React.js, Express.js, Node.js and MongoDB. The modular architecture separates presentation, business logic and data persistence, making the application easier to maintain and extend.