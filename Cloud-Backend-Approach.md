# 1\. Cloud Backend Approach

## Cloud Backend Technology Stack

The backend of the Ticket Reservation Application is implemented using Spring Boot REST API with a PostgreSQL relational database hosted in the cloud.

## Backend Framework: Spring Boot

Spring Boot was selected because it:

  * Provides built-in support for RESTful web services
  * Integrates easily with relational databases through Spring Data JPA
  * Supports declarative transaction management
  * Simplifies cloud deployment
  * Integrates seamlessly with JUnit 5 for testing

The system exposes REST endpoints for:

  * User registration
  * Event browsing and filtering
  * Ticket reservation and cancellation
  * Administrative event management

This ensures a clear separation between frontend and backend components while maintaining scalability and maintainability.

## Database: PostgreSQL

PostgreSQL was selected because:

  * It is a robust relational database system
  * It ensures ACID compliance
  * It supports transactional consistency
  * It integrates easily with Spring Boot via JPA

The database is hosted on a cloud platform to satisfy the non-functional requirement that the system be cloud-based and highly available.

## Why This Approach Is Suitable for This Project

This architecture:

  * Meets the requirement of supporting concurrent users
  * Ensures data consistency
  * Remains simple and manageable for a student project
  * Avoids unnecessary complexity, such as microservices or distributed systems

The solution strikes a balance between realism and academic feasibility.
