# Database

PostgreSQL (Supabase in production, the `postgres` service from the repo-root `docker-compose.yml` locally).

## Source of truth

`backend/schema.sql` owns every table, column, index, and RLS policy. There are no EF Core migrations, and the API never calls `Database.Migrate()`. See [ADR 0001](../decisions/0001-schema-sql-instead-of-ef-migrations.md).

- Every statement is idempotent (`IF NOT EXISTS`), so re-applying the file is safe.
- The file runs in one transaction.
- EF Core entity configurations in `src/CareerPlatform.Api/Infrastructure/Persistence/Configurations/` must mirror the column names, lengths, and indexes declared in `schema.sql`.
- The foreign keys, CHECK constraints, extra indexes and RLS in the "Integrity and performance hardening" section of `schema.sql` are database-side guards. EF does not need to model them. FKs are `DEFERRABLE INITIALLY DEFERRED`, so insert order inside one `SaveChanges` does not matter. Services still check that a referenced row exists before writing, so a bad id returns 400/404 instead of a database error.

## Applying the schema

```bash
# Local (Docker): applied automatically on first start of an empty volume
docker compose up -d postgres

# Any environment
psql "$DATABASE_URL" -f backend/schema.sql
```

### Supabase SQL editor

1. Check which schema the API uses: `DATABASE_SCHEMA` in the VPS `.env.prod` (Npgsql `Search Path`, default `public`).
2. If it is `careerplatform`, uncomment the two lines after `START TRANSACTION;` at the top of `schema.sql` (`CREATE SCHEMA ...` and `SET LOCAL search_path ...`). Leave them commented for `public`.
3. Paste the whole file and click Run. The first NOTICE says which schema it applied to.
4. Read the WARNING lines, if any. Each one names a constraint or unique key that existing rows break. The constraint still guards new writes. Fix the rows and run the file again.

The file is safe to run on a live database: it only adds objects, every statement is re-runnable, and it runs in one transaction.

Deploy order for a schema change: database, then backend, then frontend.

## Changing the schema

1. Edit the entity in `Features/<Feature>/Domain/` and its `IEntityTypeConfiguration` in `Infrastructure/Persistence/Configurations/`.
2. Add the matching idempotent DDL to `schema.sql` (`CREATE TABLE IF NOT EXISTS`, `ALTER TABLE ... ADD COLUMN IF NOT EXISTS`, `CREATE INDEX IF NOT EXISTS`).
3. Apply it to your local database and run the integration tests.
4. Apply it to staging, then production, before deploying the code that depends on it.

Never rename or drop a column in the same release that stops using it. Ship the code change first, then remove the column in a later release.

## Table groups

| Area | Tables |
|---|---|
| Identity and profile | `UserProfiles`, `PendingRegistrations`, `StudentEducations`, `StudentPreferences`, `UserSkills` |
| Catalog and learning | `Courses`, `CourseCategories`, `CourseLessons`, `CourseContents`, `CourseReviews`, `LearningPaths`, `LearningProgress`, `ProgressLogs`, `Languages`, `Sections`, `Topics`, `Products` |
| Commerce | `SubscriptionPlans`, `Subscriptions`, `Orders`, `OrderInvoices`, `Transactions`, `Enrollments`, `Coupons`, `PlacementPlans`, `MentorshipPlans` |
| Practice and assessments | `PracticeQuestions`, `PracticeQuestionBanks`, `PracticeQuestionBankItems`, `PracticeBookmarks`, `Assessments`, `AssessmentQuestions`, `AssessmentTestCases`, `AssessmentAttempts`, `AssessmentAttemptAnswers` |
| Interviews | `InterviewQuestions`, `InterviewRubrics`, `MockInterviewSessions` |
| Mentorship and meetings | `Mentors`, `MentorSlots`, `MentorAssignments`, `MentorReviews`, `MeetingBookings`, `AdminMeetings` |
| Placement | `PlacementCompanies`, `PlacementRoles`, `OfferLetters` |
| Resumes | `ResumeTemplates`, `ResumeDrafts`, `ResumeSubmissions`, `StudentResumeUploads` |
| Content and CMS | `Posts`, `CmsBanners`, `CmsFaqs`, `CmsTestimonials`, `CmsNavigationLinks`, `CmsHomepageConfigs` |
| Messaging and support | `Notifications`, `Broadcasts`, `SupportTickets`, `SupportTicketMessages`, `Certificates` |
| Platform | `PlatformSettings`, `AdminAuditLogs` |
| Legacy (unmapped) | `Plans` (superseded by `SubscriptionPlans`; see the comment in `schema.sql`) |

## Seed data

`Infrastructure/Persistence/Seed/DatabaseSeeder` runs the idempotent seeders (roles, admin user, platform settings) when invoked from `Program.cs`. The subscription catalog is not seeded. It is reconciled from `application.properties` by `PricingReconciliationService` (see [ADR 0003](../decisions/0003-single-source-for-pricing.md)).

## Keys and constraints

| Kind | Where |
|---|---|
| Primary key | Every table: surrogate `"Id"` (identity int, or the auth user id string for `UserProfiles`). |
| Alternate (candidate) keys | Unique indexes on natural keys: `UserProfiles.Email`, every `Slug`, the `Code` columns, `Certificates.VerificationCode`, `Orders.RazorpayOrderId`, one-row-per-user tables (`StudentPreferences`, `StudentResumeUploads`), and composite keys on junction-style tables (`PracticeQuestionBankItems (BankId, QuestionId)`, `PracticeBookmarks (UserId, PracticeQuestionId)`, `UserSkills (UserId, SkillName)`, `CourseReviews (UserId, CourseId)`, `Topics (SectionId, Slug)`). |
| Foreign keys | Every non-polymorphic reference. User-owned data cascades on user delete. Orders, invoices, enrollments, posts and ticket messages block it. Optional pointers (assignee, reviewer, linked mentor account) are set to NULL. |
| CHECK | Prices and amounts `>= 0`, ratings 1–5, percentages 0–100, slot end after start, coupon window order. Only rules the request validators already enforce. |

Intentionally without an FK:

- Polymorphic references: `Orders` / `Enrollments` (`ProductType`, `ProductId`), `LearningProgress` (`ResourceType`, `ResourceId`), `AdminAuditLogs.TargetId`.
- Audit columns (`CreatedBy`, `UpdatedBy`, `ModeratedBy`, `AdminAuditLogs.ActorUserId`): may be `system` and must outlive the actor.
- `OrderInvoices.OrderId`: the payment-gateway order id, stored as a snapshot.

Topic slugs must be unique per track (URLs are `/tutorials/{track}/{topic}`). The database enforces uniqueness per section only, because enforcing it per track would need `LanguageId` copied onto `Topics`, which breaks 3NF. `ContentService` enforces the track-wide rule.

## Normalization

**2NF** holds everywhere: every table has a single-column key, and junction-style tables key their extra columns (`OrderIndex`, `AwardedMarks`) on the whole composite.

**3NF / BCNF** hold except for these deliberate copies.

| Column(s) | Copy of | Why it stays |
|---|---|---|
| `MeetingBookings.StudentName/StudentEmail`, `MentorReviews.StudentName`, `AdminMeetings.MentorName/StudentName/StudentEmail`, `OrderInvoices.CustomerEmail`, `Transactions.PlanName`, `AdminAuditLogs.ActorEmail` | `UserProfiles`, `SubscriptionPlans` | Point-in-time snapshot. An invoice or audit entry must show the value at the time of the event. |
| `UserProfiles.PlanName` | active `Subscriptions` row | Read on every authenticated request. Set by `PaymentService` on purchase and reset by `SubscriptionExpirySweeper`. |
| `Mentors.Rating`, `Mentors.TotalReviews` | aggregate of `MentorReviews` | The mentor list sorts and shows them. Recomputed when a review is written. |
| `Coupons.RedeemedCount`, `Broadcasts.RecipientCount`, `Posts.WordCount/CharCount`, `Assessments.QuestionsCount/TotalMarks` | counts of child rows or text | Counter caches for list pages. `Assessments.QuestionsCount` can also be set by hand in the admin form, so it can drift from `AssessmentQuestions`. |
| `Mentors.Name/Email` | `UserProfiles` when `UserId` is set | Mentors can be onboarded before they have an account. |

**1NF** has these known exceptions, all stored as comma-separated text:

| Column | Used for |
|---|---|
| `Topics.CompanyTags`, `PracticeQuestions.CompanyTags`, `InterviewQuestions.CompanyTags` | company filter chips |
| `Posts.Tags` | blog tag filter (`ILIKE '%tag%'`, which no B-tree index can serve) |
| `Mentors.Expertise`, `PlacementCompanies.HiringRoles`, `StudentPreferences.PreferredLocations` | display and simple filters |

JSON document columns (`LearningPaths.MilestonesJson`, `ResumeDrafts.ContentJson`, `AssessmentQuestions.OptionsJson` / `StarterCodeJson`, `MockInterviewSessions.RubricReportJson`, `AssessmentAttempts.AnswersJson`) are read and written as one value and never queried inside, so they count as atomic.

Fixing the comma-separated columns means adding junction tables (for example `Tags` plus `PostTags`, `TopicCompanyTags`) and changing the matching EF entities, services and DTOs in the same release. That is a code change, not a schema-only change.

Columns that exist only in the database: the `"Version"` columns on several tables are not mapped by EF and stay at 0. `Plans` is legacy and unmapped.
