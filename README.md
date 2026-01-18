# Job Application Tracker – Backend Project

## 1. User Story

**As a job seeker,**
**I want to record and track my job applications,**
**so that I can easily monitor application status, interviews, and outcomes in one place.**

---

## 2. Acceptance Criteria

The user story is considered **complete** when the following conditions are met:

* The user can add a new job application with the following details:

  * Company name
  * Role
  * Applied date
  * Status (Applied / Interview / Rejected / Offer)
  * Notes

* The user can view all job applications

* The user can update the status of an existing application

* The user can add or update notes for an application

* The user can filter job applications based on status

---

## 3. Architecture Overview

The project follows a **Layered Architecture**, which is commonly used in Spring Boot backend applications.

```
Controller Layer
      ↓
Service Layer
      ↓
Repository Layer
      ↓
Database (MySQL / H2)
```

### 3.1 Controller Layer

**Responsibilities:**

* Handle incoming HTTP requests
* Perform basic request validation
* Return appropriate HTTP responses

**Does NOT contain:**

* Business logic
* Database access logic

---

### 3.2 Service Layer

**Responsibilities:**

* Implement business logic
* Handle application status updates
* Perform validations and rules
* Coordinate between controller and repository layers

---

### 3.3 Repository Layer

**Responsibilities:**

* Handle database operations
* Perform CRUD actions
* Use Spring Data JPA for persistence

---

### 3.4 Database Layer

**Responsibilities:**

* Store job application data
* Maintain data consistency
* Support filtering and querying

Initial design includes a single table for job applications.

---

## 4. Methodologies Followed

* **Agile methodology** with incremental development
* **RESTful API design principles**
* **Separation of concerns** across layers
* **KISS principle** (Keep It Simple)
* Design is **future-ready** for enhancements like authentication or AI integration

---

## 5. Scope Clarifications

### Included in Phase 1

* Backend-only implementation
* REST APIs for job application management
* Database persistence

### Not Included in Phase 1

* Authentication / Authorization
* Frontend UI
* Notifications
* Advanced analytics

---

## 6. Future Enhancements (Optional)

* Add authentication (JWT-based)
* Multi-user support
* AI-based insights on job applications
* Follow-up recommendations

---

**This document serves as the foundational reference for the Job Application Tracker backend project.**
