# AYVORA – Low-Level Design (LLD)

**Project Name:** AYVORA  
**Document Type:** Low-Level Design  
**Architecture:** MERN Stack  
**Backend:** Node.js and Express.js  
**Frontend:** React.js  
**Database:** MongoDB

---

## 1. Introduction

This document describes the detailed implementation structure of AYVORA, including its frontend modules, backend responsibilities, authentication workflow, database design and API communication.

The objective is to explain how individual application components work together to provide food ordering and administrative functionality.

## 2. Frontend Design

The frontend is developed using React.js.

### 2.1 Frontend Responsibilities

- Render application pages and components.
- Handle user interactions.
- Display restaurant and food information.
- Manage shopping cart interactions.
- Communicate with backend APIs through Axios.
- Display order history and reviews.
- Provide separate customer and administrator interfaces.

### 2.2 Frontend Module Structure

| Module | Responsibility |
|---|---|
| Authentication | Login and user authentication interface |
| Restaurant | Restaurant browsing interface |
| Food Menu | Food listing and selection |
| Cart | Cart item management |
| Checkout | Checkout interaction |
| Orders | Order history display |
| Reviews | Review submission interface |
| Admin Dashboard | Administrative interface |

The modules represent functional responsibilities rather than verified filenames or component paths.

## 3. Backend Design

The backend is developed using Node.js and Express.js.

### 3.1 Backend Responsibilities

- Define REST API routes.
- Process incoming requests.
- Validate request information.
- Handle authentication and authorization.
- Execute application logic.
- Communicate with MongoDB through Mongoose.
- Return structured responses to the frontend.

### 3.2 Backend Module Design

| Module | Responsibility |
|---|---|
| User Module | User-related operations |
| Authentication | JWT authentication |
| Food Module | Food information retrieval and management |
| Restaurant Module | Restaurant-related operations |
| Cart Module | Cart-related operations |
| Order Module | Order processing and retrieval |
| Review Module | Review-related operations |
| Admin Module | Administrative operations |

## 4. Database Design

MongoDB is used as the primary database, with Mongoose for schema modeling and database operations.

### 4.1 Logical Database Entities

**User Entity**

Purpose: Stores customer and administrator information.

Representative attributes:
- User identifier
- Name
- Email
- Password hash
- Role

**Restaurant Entity**

Purpose: Stores restaurant-related information.

Representative attributes:
- Restaurant identifier
- Restaurant name
- Restaurant description
- Restaurant details

**Food Entity**

Purpose: Stores food menu information.

Representative attributes:
- Food identifier
- Food name
- Description
- Price
- Associated restaurant information

**Order Entity**

Purpose: Stores customer order information.

Representative attributes:
- Order identifier
- Customer reference
- Selected food items
- Quantity information
- Order total
- Order-related status information

**Review Entity**

Purpose: Stores customer feedback.

Representative attributes:
- Review identifier
- Customer reference
- Relevant food or restaurant reference
- Review content
- Rating, if supported by the implemented model

*Note: These are logical attributes for documentation. The exact field names, data types, references and required fields must match the existing Mongoose schemas.*

### 4.2 Logical Entity Relationship Diagram

```mermaid
erDiagram
    USER ||--o{ ORDER : places
    USER ||--o{ REVIEW : submits
    RESTAURANT ||--o{ FOOD : offers
    RESTAURANT ||--o{ REVIEW : receives
    ORDER }o--o{ FOOD : contains

    USER {
        string userId
        string name
        string email
        string passwordHash
        string role
    }

    RESTAURANT {
        string restaurantId
        string name
        string description
    }

    FOOD {
        string foodId
        string name
        string description
        number price
    }

    ORDER {
        string orderId
        string userId
        number total
        string status
    }

    REVIEW {
        string reviewId
        string userId
        string content
        number rating
    }
```

This diagram illustrates the logical relationships between the application entities. The actual implementation may use embedded documents or MongoDB references depending on the existing schemas.

## 5. API Design

The backend provides REST APIs that are accessed by the frontend through Axios.

### 5.1 Known API Routes

| API Route | Purpose |
|---|---|
| `/api/foods` | Food-related operations |
| `/api/user` | User-related operations |

### 5.2 API Operations by Module

The following describes the functional API responsibilities. Specific HTTP methods, route suffixes and request fields should be taken from the actual Express route definitions.

| Module | API Responsibility |
|---|---|
| User | User-related requests |
| Authentication | Login and token validation |
| Food | Retrieve and manage food information |
| Restaurant | Retrieve restaurant information |
| Cart | Manage cart selections |
| Checkout | Submit checkout information |
| Orders | Create and retrieve order information |
| Reviews | Submit and retrieve reviews |
| Admin | Authorized management operations |

### 5.3 API Request and Response Structure

General request example:

```json
{
  "foodId": "FOOD_ID",
  "quantity": 2
}
```

Illustrative response structure:

```json
{
  "success": true,
  "message": "Request processed successfully",
  "data": {}
}
```

These examples demonstrate the intended API communication structure, not guaranteed response formats from every existing endpoint.

## 6. Authentication Implementation

AYVORA uses JSON Web Tokens for authentication.

### 6.1 Authentication Workflow

1. User enters login information.
2. Frontend sends the authentication request to the backend.
3. Backend retrieves the relevant user information.
4. Credentials are verified.
5. Backend issues a JWT after successful authentication.
6. Frontend uses the authentication token for protected requests.
7. Backend validates the token before processing protected operations.

### 6.2 Authorization Workflow

- Customer accounts access customer-facing functionality.
- Administrator accounts access authorized administrative functionality.
- Backend authorization checks prevent unauthorized access to protected operations.

### 6.3 Authentication Pseudocode

```text
FUNCTION authenticateUser(credentials):

    Retrieve user using submitted credentials

    IF user does not exist:
        RETURN authentication error

    Verify submitted password

    IF password is invalid:
        RETURN authentication error

    Generate JWT for authenticated user

    RETURN successful authentication response
```

The pseudocode represents the authentication process conceptually. Actual implementation details should follow the existing backend code.

## 7. Cart Management Logic

The cart module allows customers to manage selected food items.

### Workflow

1. Customer browses the food menu.
2. Customer selects a food item.
3. Customer adds the item to the cart.
4. Cart maintains the selected items and their quantities.
5. Customer can modify or remove selections.
6. Cart information is used during checkout.

### Cart Calculation

The general calculation is:

\[
\text{Item Total} = \text{Price} \times \text{Quantity}
\]

\[
\text{Cart Total} = \sum \text{Item Totals}
\]

The final calculation should follow the pricing and checkout logic implemented in the application.

## 8. Checkout and Order Management Logic

### Checkout Workflow

1. Customer reviews selected cart items.
2. Application collects the information required by the implemented checkout flow.
3. Frontend submits the checkout request.
4. Backend validates and processes the request.
5. Order information is stored in MongoDB through Mongoose.
6. Frontend receives the backend response.

### Order History Workflow

1. Customer opens the order history section.
2. Frontend requests relevant order information.
3. Backend processes the request.
4. Relevant customer order records are retrieved.
5. Order information is displayed in the frontend.

Online payment gateway processing and real-time order tracking are not part of the documented implemented functionality.

## 9. Review Module Logic

1. Customer accesses the review interface.
2. Customer enters feedback.
3. Frontend submits the review information.
4. Backend validates the request.
5. Review information is stored using the database model.
6. The application returns the operation result.

The review association and rating validation should follow the actual implementation.

## 10. Admin Module Logic

The admin module provides management functionality for authorized administrators.

### Workflow

1. Administrator authenticates.
2. Backend validates the JWT.
3. Backend verifies the administrator role.
4. Authorized administrator accesses the dashboard.
5. Administrator performs supported food management operations.
6. Backend processes the operations and updates the relevant database information.

## 11. Error Handling and Validation

The application should handle common operational errors, including:

- Invalid authentication information.
- Missing or invalid request data.
- Unauthorized access.
- Invalid food item references.
- Database operation failures.
- Unsuccessful checkout requests.
- Invalid review submissions.

The backend should return appropriate HTTP status codes and error messages according to the existing API implementation.

## 12. Security Considerations

- JWT-based authentication.
- Role-based authorization.
- Secure password handling.
- Validation of protected requests.
- Backend-side validation of submitted information.
- Restricted access to administrator functionality.

## 13. Frontend and Backend Communication

Axios is used to send HTTP requests from the React frontend to the Express backend.

General communication flow:

```mermaid
sequenceDiagram
    actor Customer
    participant React
    participant Axios
    participant Express
    participant Mongoose
    participant MongoDB

    Customer->>React: Select food item
    React->>Axios: Initiate API request
    Axios->>Express: Send HTTP request
    Express->>Express: Validate request
    Express->>Mongoose: Execute database operation
    Mongoose->>MongoDB: Query or update data
    MongoDB-->>Mongoose: Return result
    Mongoose-->>Express: Return database result
    Express-->>Axios: Send API response
    Axios-->>React: Return response
    React-->>Customer: Update interface
```

## 14. Conclusion

The AYVORA low-level design describes how individual frontend components, backend modules, database entities and authentication mechanisms work together.

The application uses React.js for the user interface, Node.js and Express.js for backend processing, MongoDB for data persistence, Mongoose for database modeling and JWT for authentication.

This modular implementation provides a structured foundation for maintaining and extending the food ordering application.