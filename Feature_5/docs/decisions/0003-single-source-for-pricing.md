# 0003. `application.properties` is the single source for subscription pricing

Status: Accepted

## Context

Subscription plans were defined in three places:

1. `SubscriptionSeed__Plans__*` in `.env`, inserted on first boot by `SubscriptionPlanSeeder`.
2. `pricing.plans.*` in `application.properties`, reconciled by `PricingReconciliationService`.
3. The legacy `Plan` entity mapped to the `Plans` table.

The reconciler creates missing plans, updates changed ones, and deactivates plans absent from config. That made the seeder redundant. It also made the seed values misleading, because the reconciler overwrote them on the same boot. Nothing in the application read or wrote the `Plan` entity.

## Decision

- `pricing.plans.*` in `backend/application.properties` is the only place plans and prices are defined.
- `SubscriptionPlanSeeder`, `SubscriptionSeedOptions`, and the `SubscriptionSeed__*` keys are removed.
- The `Plan` entity, its EF configuration, and `AppDbContext.Plans` are removed. The `Plans` table stays in `schema.sql`, marked legacy, so no database is altered. An operator may drop it after checking its contents.

## Consequences

- To change what students pay, edit `application.properties`. The running instance picks it up without a restart.
- If `pricing.reconcileFromConfig=false`, nothing creates plans automatically. Admins manage them through the admin subscription-plan API.
- Removed code is archived outside the source tree for reference until the change is merged.
