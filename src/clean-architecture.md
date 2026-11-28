# Clean Architecture in .NET

## Session 1 — From Single-Project ASP.NET Core to Clean Architecture

1. Baseline Walkthrough — An ASP.NET Core Controller Using EF Core Directly
2. Business Rules, Application Logic, and Data Access Responsibilities
3. Separation of Concerns and the Single Responsibility Principle
4. Clean Architecture Layers — Domain, Application, Infrastructure, and Presentation
5. The Dependency Rule — Compile-Time Dependencies and Runtime Call Flow
6. Dependency Inversion and Dependency Injection
7. .NET Solution Structure and Project References
8. Domain Entities and Business Rules
9. Application Use Cases, Input and Output Models, and Interfaces
10. Infrastructure Implementations and External Dependencies
11. Presentation Responsibilities — Controllers, HTTP Requests, and Responses
12. The Composition Root and Service Registration in `Program.cs`
13. Live Refactoring — Moving `CreateProduct` Logic Out of the Controller

## Session 2 — EF Core, Repository Pattern, Unit of Work, and End-to-End Integration

1. EF Core `DbContext`, Entity Configuration, and Migrations in Infrastructure
2. The Repository Pattern — Contracts and EF Core Implementations
3. Choosing Repository Methods Around Use Cases
4. The Unit of Work Pattern — Coordinating Changes Across Repositories
5. How `DbSet` and `DbContext` Provide Repository and Unit of Work Behavior
6. Where Custom Repository and Unit of Work Interfaces Add Value
7. `SaveChangesAsync`, Shared `DbContext`, and Transaction Boundaries
8. Request Validation and Domain Rule Enforcement
9. Mapping Use Case Outcomes to HTTP Responses
10. Live Refactoring — Completing `CreateProduct` from Controller to Database
11. Read Use Case — Implementing `GetProductById` with a DTO
12. Unit Testing Domain Rules and Application Use Cases
13. Integration Testing EF Core Persistence and the HTTP Endpoint
14. Common Pitfalls — Business Logic in Controllers, EF Core Leaks, and `SaveChanges` Inside Repositories
