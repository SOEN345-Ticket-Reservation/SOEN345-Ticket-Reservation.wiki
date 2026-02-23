
### 2. The system follows a four-layer layered architecture:

**UI Layer → Domain (Service) Layer → Repository Layer → Cloud Database**

This structure improves modularity, testability, and maintainability.

### 2.1 UI Layer

The UI layer is responsible for:

  * Displaying events
  * Collecting user input
  * Sending HTTP requests to the backend
  * Displaying confirmations or errors

The UI does not contain business logic. It communicates with the backend via REST endpoints.

### 2.2 Domain Layer (Service Layer)

The Domain Layer contains the core business logic of the application.

Example service classes:

  * EventService
  * ReservationService
  * UserService
  * AdminService

Responsibilities:

  * Validating business rules
  * Ensuring ticket availability
  * Managing reservation logic
  * Handling cancellations
  * Coordinating database transactions

This layer acts as the central control point of the system.

### 2.3 Repository Layer

The Repository Layer uses Spring Data JPA to interact with the database.

Example repositories:

  * EventRepository
  * ReservationRepository
  * UserRepository

Responsibilities:

  * Performing CRUD operations
  * Executing database queries
  * Persisting entities

This layer contains no business logic. It strictly handles data access.

### 2.4 Cloud Database Layer

The Cloud Layer consists of:

  * Cloud-hosted PostgreSQL database
  * Cloud-deployed backend application

The backend connects securely to the cloud database using environment-based configuration. This satisfies the requirement that the system be cloud-based and capable of supporting concurrent access.
