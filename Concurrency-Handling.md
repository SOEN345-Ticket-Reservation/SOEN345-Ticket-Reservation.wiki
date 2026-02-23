### 3\. Concurrency Handling Strategy

One of the non-functional requirements of the system is to support concurrent users without performance degradation, which is particularly important during ticket reservation operations.

#### 3.1 Concurrency Problem Scenario

If two users attempt to reserve the last available ticket at the same time, the system must prevent both reservations from succeeding, which would result in inconsistent ticket counts.

#### 3.2 Concurrency Solution

The system handles concurrency using:

  * Transactional Management
  * Optimistic Locking via Versioning

##### 3.2.1 Transaction Management

All reservation operations are executed within database transactions using Spring’s `@Transactional` annotation in the service layer. This ensures:

  * Atomicity of ticket updates
  * Consistent state transitions
  * Automatic rollback in case of failure

##### 3.2.2 Optimistic Locking Using `@Version`

To prevent lost updates, optimistic locking is implemented in the `Event` entity with an `@Version` field (`private Long version;`).

When multiple users attempt to update the same event record:

  * Each update checks the version number.
  * If the version has changed (meaning another transaction updated the record first), the transaction fails.
  * The system throws an exception.
  * The user can retry the operation.

This ensures that only one successful update occurs when concurrent modifications happen.
