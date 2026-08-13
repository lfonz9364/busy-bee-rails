# Busy Bee

A full-stack marketplace that connects freelance developers with clients who have an idea but not the expertise to build it. Clients post jobs with a reward and deadline; developers apply; clients review applications, track work through to completion, and leave ratings — creating a track record developers can build a reputation on.

**Live:** [busy-bee-icmk.onrender.com](https://busy-bee-icmk.onrender.com/)

## Architecture

### Domain model

```mermaid
erDiagram
    USER ||--o| CLIENT : "has one"
    USER ||--o| DEVELOPER : "has one"
    CLIENT ||--o{ JOB : posts
    DEVELOPER |o--o{ JOB : "assigned to"
    JOB ||--o{ JOB_APPLICATION : receives
    DEVELOPER ||--o{ JOB_APPLICATION : submits
    JOB ||--o{ FEEDBACK : "rated via"
    USER ||--o{ FEEDBACK : writes

    USER {
        uuid id PK
        string email UK
        string password_digest
        string role
        boolean admin
        boolean active
        datetime deleted_at
    }
    JOB {
        uuid id PK
        string title
        integer reward
        string status
        datetime deadline
    }
    JOB_APPLICATION {
        uuid id PK
        string status
        datetime reviewed_at
    }
    FEEDBACK {
        uuid id PK
        integer rating
        string role
    }
```

### Key design decisions

**UUID primary keys (pgcrypto).** All tables use `gen_random_uuid()` primary keys rather than sequential integers, so public URLs don't leak record counts and IDs can't be enumerated.

**Role modelling: one identity, two profiles.** A single `users` table owns identity and authentication, with separate `clients` and `developers` profile tables joined 1:1. Mutual exclusivity (a user can't be both) is enforced with model validations, and a denormalised, indexed `role` column on `users` keeps common lookups cheap without joins.

**Integrity pushed into the database.** Composite unique indexes guarantee one application per developer per job and one feedback per author per job; foreign keys are enforced at the DB layer and automatically indexed. Model validations mirror the DB constraints so users get friendly errors before Postgres has to be the last line of defence.

**Status-driven workflows.** Jobs move through `open → in_progress → completed / cancelled` and applications through `pending → accepted / declined / auto_declined`, validated at the model layer and indexed for the dashboard queries that filter on them. Pending applications expire automatically: an `ExpireJobApplications` service auto-declines anything unreviewed after 5 business days.

**Application-layer cascades over DB cascades.** Deletion behaviour lives in the models (`dependent: :destroy` / `:nullify` / `:restrict_with_error`) rather than `ON DELETE CASCADE`, keeping the rules visible in code and allowing nuance — e.g. deleting a developer nullifies their job assignments instead of destroying the client's job history.

**Soft-delete archival.** Users are archived, not destroyed: a transaction flips `active`, stamps `deleted_at`, and rewrites the email to `archived_<id>_<email>` so the unique index is freed for re-registration while ratings and job history stay intact.

**N+1 discipline.** Dashboard queries eager-load their association chains (`includes(job: { client: :user })`) and live in intention-revealing model methods (`pending_job_applications`, `completed_jobs`) rather than in controllers.

### Auth & authorisation

Session-based authentication with `has_secure_password` (bcrypt). Password resets use single-use `SecureRandom` tokens that expire after 2 hours, delivered by a transactional mailer. Authorisation is handled through composable controller guards — `require_login`, `require_client`, `require_developer`, `require_admin`, `require_self_or_admin` — with a `store_location` redirect so users land back where they were after logging in.

### Testing

~1,200 lines of Minitest coverage across controllers (auth, registration, jobs, applications, feedback, password resets), the mailer, and the `ExpireJobApplications` service.

## Tech stack

- Ruby 3.4.1 / Rails 7.2.3 (ActiveRecord)
- PostgreSQL 17.8
- TailwindCSS 4.2
- Minitest, Mail, bcrypt
- Deployed on Render

## Running locally

1. `bundle install`
2. Start PostgreSQL
3. `bin/rails db:create && bin/rails db:migrate`
4. `bin/dev` (Rails server with Tailwind and JS bundler)
5. Open <http://localhost:3000>

## Future features

- Project reminders
- Payment page
- Passkey authentication

## Notes from building it

- Application-layer cascades proved a better fit than DB-layer cascades for controlled parent-record deletion
- Setting a column as an FK automatically indexes it in Rails migrations
- Model validations should mirror the DB schema — the DB constraint is the backstop, not the UX
- Ruby routes evaluate top-to-bottom, so specific paths must precede general resources
- Tailwind v4 simplified imports and precompiles CSS through the JS bundler
- `before_action` can fully handle display-only controller actions, leaving definitions empty
- Only delegate the attributes a public profile actually needs — don't expose the whole user

## Screenshots

### Login Page

![Login Page](https://github.com/user-attachments/assets/c517936e-833a-491f-8114-f384a54d62a5)

### Admin Landing Page

![Admin Landing Page](https://github.com/user-attachments/assets/b5aecf23-1247-4395-a1e1-88413622b8f1)
