# 0002. Configuration sources and precedence

Status: Accepted

## Context

The API reads configuration from several places. Operators need to know which one wins and where each kind of value belongs.

## Decision

Sources, lowest to highest precedence:

| # | Source | Holds | Committed? |
|---|---|---|---|
| 1 | `appsettings.json` | Safe defaults shared by all environments | Yes |
| 2 | `appsettings.{Development,Staging,Production}.json` | Per-environment non-secret defaults (cookie policy, log levels) | Yes |
| 3 | `backend/application.properties` | Operator-owned business settings that can change at runtime: pricing plans and the code-execution language catalog. Reloaded on change. | Yes |
| 4 | `backend/.env` (loaded by `EnvFileLoader`) | Local developer secrets and connection strings | No (`.env.example` is the template) |
| 5 | Real process environment variables | Deployed secrets (VPS `.env.prod`, container env) | No |

Rules:

- Secrets (DB URL, JWT secret, Razorpay secret, Brevo key, OTP hash key) only ever come from #4 or #5. Committed files hold placeholders at most.
- A real environment variable always beats the `.env` file. `EnvFileLoader` never overwrites a variable that is already set.
- Every section is bound to a typed `*Options` class in `Configuration/` and validated with `ValidateOnStart()`, so a missing or invalid value stops the app at boot. Code reads `IOptions<T>`. Only `Configuration/` may call `Environment.GetEnvironmentVariable`.
- A setting has exactly one home. Do not define the same business data in two sources (see ADR 0003).

## Consequences

- Adding a setting means adding an `*Options` property, its validation, and a placeholder in `.env.example` (secrets) or `appsettings.json` / `application.properties` (non-secrets).
- Precedence is documented here and in `EnvFileLoader` / `Program.cs`. Keep them in sync.
