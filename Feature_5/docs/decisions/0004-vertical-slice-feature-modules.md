# 0004. Vertical-slice feature modules in one API project

Status: Accepted

## Context

The API serves students, mentors, admins, and a mobile client from one deployable. Feature teams need to change one area without touching shared layers.

## Decision

- One project, `CareerPlatform.Api`, organised as `Features/<Feature>/{Controller,Service,Domain,Dto,Validation}` plus a `<Feature>Module.cs` that registers the feature's DI.
- Controllers stay thin. Services return `Result` / `Result<T>`, and `ResultHttpExtensions` maps them to HTTP responses (ProblemDetails on failure). Unhandled exceptions are mapped by `GlobalExceptionHandler`.
- Infrastructure (`Infrastructure/`) sits behind interfaces (`IEmailSender`, `IFileStorage`, `IPaymentGateway`, `ICacheService`, `ICodeExecutor`, and others).
- Every route is under `api/v1/`. Admin routes are under `api/v1/admin/`, and self-service routes are under `api/v1/me/`.
- Naming: a feature's primary service is `<Entity>Service` / `I<Entity>Service` in the singular, named after the feature (`ResumeService`, `PlacementReadinessService`, `CodeExecutionService`).
- Domain-only slices (`Orders`, `Students`) hold aggregates shared by several features (`Order`/`Enrollment` are used by Payments and Courses). They have no controller or module. `SliceStructureTests` permits this.

## Consequences

- Architecture tests in `tests/CareerPlatform.ArchitectureTests` enforce the layout, controller location, explicit authorization, and abstraction boundaries.
- A slice can be extracted into its own service later by moving the folder and replacing in-process calls with an HTTP client behind the same interface.
