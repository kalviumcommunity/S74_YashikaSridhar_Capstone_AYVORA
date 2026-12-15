# AYVORA – Product Requirements Document (PRD)

**Project Name:** AYVORA  
**Product Type:** Food Ordering and Restaurant Management Web Application  
**Document Type:** Product Requirements Document  
**Technology:** MERN Stack  
**Status:** Implemented Project

---

## 1. Product Overview

AYVORA is a web-based food ordering application designed to simplify the process of discovering restaurants, browsing food menus, managing a shopping cart and placing food orders.

The platform provides separate functionalities for customers and administrators. Customers can explore available food items, manage their cart, place orders, view order history and submit reviews. Administrators can manage food-related information and monitor the platform through an admin dashboard.

## 2. Problem Statement

Customers often need a convenient way to explore restaurant menus and manage food orders through a single platform. Managing food selections, maintaining order information and accessing previous orders can become difficult without an organized system.

AYVORA addresses these problems by providing a centralized web application that connects customer-facing food ordering functionality with administrative management features.

## 3. Product Objectives

- Provide an easy-to-use interface for browsing restaurants and food items.
- Allow customers to add and remove food items from their cart.
- Simplify the food selection and checkout process.
- Maintain customer order history.
- Enable customers to submit reviews.
- Provide administrators with tools to manage food-related information.
- Implement secure authentication and role-based access.

## 4. Target Users

### 4.1 Customers
Customers use the application to:
- Browse restaurants and food menus.
- Explore available food items.
- Add food items to their cart.
- Review and manage cart selections.
- Proceed through checkout.
- View previous orders.
- Submit reviews.

### 4.2 Administrators
Administrators use the application to:
- Access administrative functionality.
- Manage food-related information.
- Monitor application information through the admin dashboard.
- Perform authorized management operations.

## 5. Functional Requirements

| ID | Requirement | Description |
|---|---|---|
| FR-01 | User Authentication | Users can authenticate using the implemented authentication system. |
| FR-02 | Role Management | Customer and Admin roles have different access permissions. |
| FR-03 | Restaurant Browsing | Customers can explore restaurant information. |
| FR-04 | Food Menu | Customers can browse available food items. |
| FR-05 | Cart Management | Customers can manage selected food items in their cart. |
| FR-06 | Checkout | Customers can proceed through the order checkout workflow. |
| FR-07 | Order History | Customers can access their previous orders. |
| FR-08 | Reviews | Customers can submit reviews. |
| FR-09 | Admin Dashboard | Administrators can access the administrative interface. |
| FR-10 | Food Management | Authorized administrators can manage food-related information. |

## 6. Non-Functional Requirements

**Performance**
- The application should provide responsive interactions.
- API requests should be processed efficiently.
- Database operations should avoid unnecessary queries.

**Security**
- JWT-based authentication is used.
- Passwords and authentication information must be handled securely.
- Role-based authorization restricts administrative functionality.
- Protected operations should validate the authenticated user.

**Usability**
- The interface should be easy to navigate.
- Food browsing and cart management should be straightforward.
- The application should provide clear navigation between major sections.

**Maintainability**
- Frontend and backend responsibilities should remain separated.
- Backend functionality should be organized into reusable modules.
- Database operations should use structured models.

## 7. Major Product Modules

### 7.1 Authentication Module
Handles user authentication and access control using JWT.

### 7.2 Restaurant and Food Module
Displays restaurant information and food menu items.

### 7.3 Shopping Cart Module
Allows customers to manage selected food items before checkout.

### 7.4 Checkout Module
Handles the customer-facing order submission workflow.

### 7.5 Order Management Module
Maintains order information and allows customers to view their order history.

### 7.6 Review Module
Allows customers to submit feedback about their food ordering experience.

### 7.7 Admin Module
Provides administrative functionality for managing food-related information and accessing the dashboard.

## 8. User Stories

**Customer**
- As a customer, I want to browse restaurants so that I can explore food options.
- As a customer, I want to view food menus so that I can choose items.
- As a customer, I want to add food items to my cart so that I can manage my selections.
- As a customer, I want to complete checkout so that I can submit an order.
- As a customer, I want to view my order history so that I can track my previous purchases.
- As a customer, I want to submit reviews so that I can share feedback.

**Administrator**
- As an administrator, I want to access the admin dashboard so that I can manage the platform.
- As an administrator, I want to manage food information so that the displayed menu remains organized.
- As an administrator, I want administrative access to be restricted to authorized users.

## 9. Product Workflow

1. User opens the AYVORA application.
2. User authenticates through the login system.
3. Customer explores restaurants and food menus.
4. Customer selects food items and adds them to the cart.
5. Customer reviews the cart.
6. Customer proceeds through checkout.
7. The application processes the implemented order workflow.
8. Customer can access order history and submit reviews.

Administrators follow a separate authorized workflow through the admin dashboard.

## 10. Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React.js |
| Backend | Node.js |
| Backend Framework | Express.js |
| Database | MongoDB |
| ODM | Mongoose |
| Authentication | JSON Web Token (JWT) |
| HTTP Requests | Axios |
| API Testing | Postman |
| UI Design | Figma |

## 11. Project Scope

**Included**
- Customer authentication.
- Customer and Admin roles.
- Restaurant and food browsing.
- Shopping cart.
- Checkout workflow.
- Order history.
- Customer reviews.
- Admin dashboard and food management.

**Not included in the implemented scope**
- Online payment gateway integration.
- Real-time order tracking using Socket.IO.
- Live delivery partner tracking.
- Automated delivery assignment.

## 12. Success Criteria

The project is considered successful when:
- Users can access the application and authenticate.
- Customers can browse restaurant and food information.
- Cart functionality supports food selection and management.
- Customers can complete the implemented checkout workflow.
- Order information can be accessed through order history.
- Customers can submit reviews.
- Administrative functionality is accessible to authorized administrators.

## 13. Conclusion

AYVORA provides an integrated food ordering experience through a full-stack web application. It combines customer-facing ordering features with administrative functionality while using a MERN-based architecture and JWT authentication.