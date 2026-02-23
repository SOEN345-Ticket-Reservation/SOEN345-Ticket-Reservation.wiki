# Non-Functional Requirements

## Concurrency

The system must prevent double booking by ensuring atomic seat updates.

## Availability

The system must be cloud-deployed and maintain high uptime (≥99%).

## Performance

  * Search operations must return within 2 seconds.
  * Reservation confirmation must complete within 3 seconds.

## Security

  * Passwords must be encrypted.
  * Role-based access control must separate Customer and Admin.

## Reliability

  * CI/CD must validate every commit.
  * Unit tests must run automatically.
