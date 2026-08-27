# CampusShowcase

**CampusShowcase** is a full-stack student developer community platform where university builders can present technical projects, discover peer work, and find teammates for hackathons, capstones, and open-source collaboration.

> **Project status:** CampusShowcase is designed for a small, invitation-only student pilot. The public directory, collaboration board, in-app notifications, private reporting, and administrator moderation workspace are implemented. University-email OTP delivery is provider-ready but intentionally inactive until a verified sending domain and server-only email credentials are configured.

**Live site:** [campusshow-edbwbxgr.manus.space](https://campusshow-edbwbxgr.manus.space)

## Contents

- [Why CampusShowcase](#why-campusshowcase)
- [Core capabilities](#core-capabilities)
- [Technology stack](#technology-stack)
- [Architecture](#architecture)
- [Quick start](#quick-start)
- [Environment configuration](#environment-configuration)
- [Database workflow](#database-workflow)
- [Routes](#routes)
- [Trust, safety, and moderation](#trust-safety-and-moderation)
- [University-email verification](#university-email-verification)
- [Testing and quality checks](#testing-and-quality-checks)
- [Deployment](#deployment)
- [Repository structure](#repository-structure)
- [Contributing](#contributing)
- [References](#references)

## Why CampusShowcase

Student builders often distribute their work across disconnected portfolios, repositories, chat groups, and event pages. CampusShowcase brings project discovery, student profiles, collaboration requests, and community safeguards into one focused space. It is built for real student work rather than fabricated engagement: seeded content may help explain the interface, but comments, upvotes, replies, and reports are always created by authenticated community members.

| Audience | What CampusShowcase provides |
|---|---|
| **Student builders** | A public developer profile and an accessible place to explain projects, technology choices, and live work. |
| **Students exploring peer work** | Search, category filters, technology filters, latest/most-upvoted sorting, project details, and saved collections. |
| **Hackathon and capstone teams** | A structured teammate board where students can state an idea, needed roles, and a preferred contact route. |
| **Community administrators** | Private reporting and an administrator-only moderation queue for reviewing concerns and taking measured action. |

## Core capabilities

### Profiles and authentication

CampusShowcase uses Manus OAuth for authentication. Authenticated members can create and edit a developer profile with their name, university/major, biography, GitHub, LinkedIn, personal website, visual profile color, and technology tags. Public project and profile discovery remains available without sign-in, while actions that change or reveal private data are protected.

### Project showcase

Students can submit technical projects with a title, tagline, Markdown description, category, technology tags, repository URL, live-demo URL, and thumbnail. The directory supports keyword search, category and technology filtering, and sorting by either latest submissions or upvotes. Each project has a detailed page with formatted Markdown, author context, external links, upvotes, saves, and a discussion thread.

Project owners can edit or delete only their own projects. The server enforces ownership checks; interface controls are not the sole security boundary.

### Collaboration board

The teammate board collects exactly three practical fields: **Project Idea**, **Roles Needed**, and **Contact/Discord handle**. Students can reply through the platform, and original posters receive an in-app notification. Sample opportunities direct users to the real reply flow rather than presenting misleading external contact details.

### Personal collections and notifications

Authenticated students can save projects to a private collection for later review. The notification menu keeps alerts scoped to the recipient and supports unread counts, individual read status, and marking all notifications as read. Notifications are created for project upvotes, project comments, and teammate-request replies; self-notifications are suppressed.

### Community reporting and administrator moderation

Verified students can privately report inappropriate projects, profiles, comments, or teammate requests. The system rejects self-reports and duplicate reports from the same member for the same target. Each report preserves contextual snapshots so moderators can understand the original concern even after content has been removed.

Administrators access the moderation queue at `/admin/moderation`. They can filter by status, mark reports reviewed or dismissed, remove reported projects/comments/teammate requests, hide a profile from public discovery, and restore a hidden profile when appropriate. Only users with the `admin` role can call the moderation procedures or open the dashboard.

## Technology stack

| Layer | Technology | Purpose |
|---|---|---|
| Frontend | React 19, TypeScript, Tailwind CSS 4, shadcn/ui | Responsive, accessible community interface. |
| Routing | Wouter | Client-side route handling. |
| Backend | Node.js, Express 4, tRPC 11 | Typed server procedures and API boundary. |
| Data access | Drizzle ORM | Typed SQL schema and migration workflow. |
| Database | MySQL/TiDB-compatible database | Persistent users, projects, engagement, reports, and notifications. |
| Authentication | Manus OAuth | Secure managed sign-in and session handling. |
| Object storage | S3-compatible managed storage | Project thumbnail uploads without storing file bytes in the database. |
| Validation | Zod | Shared, server-side input validation. |
| Tests | Vitest | Unit and procedure-level contract coverage. |

## Architecture

The application follows a typed, tRPC-first design. React screens call typed procedures through the client binding. Protected procedures receive the authenticated user from the server context, database helpers isolate query logic, and Drizzle defines the schema and migrations. This keeps validation and authorization on the server rather than relying on browser state.

```text
Browser (React + Tailwind + shadcn/ui)
        │
        ▼
tRPC client / React Query
        │
        ▼
Express + tRPC router ── Manus OAuth session context
        │
        ├── Server-side Zod validation and authorization
        ├── Drizzle ORM ── MySQL/TiDB database
        └── S3-compatible storage ── project thumbnails
```

> The core security rule is simple: visual controls improve usability, but authorization, validation, and sensitive state changes are enforced on the server.

## Quick start

### Prerequisites

Use **Node.js 22+**, **pnpm 10+**, and access to a MySQL/TiDB-compatible database. A self-hosted environment also requires OAuth credentials compatible with the configuration described below.

### Install and run

```bash
git clone https://github.com/YOUR-USERNAME/campusshowcase.git
cd campusshowcase
pnpm install
pnpm dev
```

The development server prints the local address when it starts. Open that address in a browser and use the root route (`/`) to browse the project directory.

### Prepare local configuration

Create an **untracked** `.env` file based on [`ENVIRONMENT.md`](./ENVIRONMENT.md). Do not commit populated credentials, database URLs, private OAuth values, or email-provider keys.

```bash
# Generate migration SQL after a schema change
pnpm drizzle-kit generate

# Run static type checks and tests
pnpm check
pnpm test
```

## Environment configuration

Managed deployments provide core application variables automatically. For a self-hosted installation, define the following variables in your deployment platform's secret manager or an untracked local `.env` file.

| Variable | Visibility | Purpose |
|---|---|---|
| `DATABASE_URL` | Server only | MySQL/TiDB-compatible connection string. |
| `JWT_SECRET` | Server only | Signs secure session and OTP-related values. |
| `VITE_APP_ID` | Client-visible | OAuth application identifier. |
| `OAUTH_SERVER_URL` | Server only | OAuth service base URL. |
| `VITE_OAUTH_PORTAL_URL` | Client-visible | Starts the user-facing OAuth flow. |
| `OWNER_OPEN_ID` | Server only | Optionally maps the project owner to the initial `admin` role. |
| `BUILT_IN_FORGE_API_URL` | Server only | Managed service URL for storage and other platform capabilities. |
| `BUILT_IN_FORGE_API_KEY` | Server only | Token used for protected server-side storage requests. |
| `RESEND_API_KEY` | Server only | Enables sending university-email OTPs after email-provider setup. |
| `RESEND_FROM_EMAIL` | Server only | Provider-verified sender identity, for example `CampusShowcase <verify@your-domain.example>`. |

> **Never expose server-only variables with a `VITE_` prefix, commit `.env` files, or place email API keys in browser code.**

## Database workflow

The schema lives in [`drizzle/schema.ts`](./drizzle/schema.ts) and migrations live in [`drizzle/`](./drizzle/). The database models include users, projects, upvotes, comments, saved projects, teammate posts/replies, notifications, content reports, profile visibility controls, and one-time email-verification code records.

When changing the schema, follow this sequence:

1. Update `drizzle/schema.ts`.
2. Generate the SQL migration with `pnpm drizzle-kit generate`.
3. Review the generated SQL carefully, particularly `ALTER` and `DROP` operations.
4. Apply the migration in the target environment.
5. Add or update database helpers in `server/db.ts`.
6. Extend server procedures and automated tests before connecting the interface.

Project thumbnails are stored in S3-compatible object storage. Database records store only the resulting object URL or key; raw image bytes are never stored as database columns.

## Routes

| Route | Access | Description |
|---|---|---|
| `/` | Public | Project directory with search, filters, and sort controls. |
| `/projects/:slug` | Public | Project details, Markdown content, engagement controls, and comments. |
| `/projects/:slug/edit` | Owner only | Edit an existing project. |
| `/submit` | Verified student | Project-submission form. |
| `/profile/:id` | Public / owner editable | Student portfolio and profile editing entry point. |
| `/saved` | Authenticated | Private saved-project collection. |
| `/teammates` | Public / verified to post or reply | Collaboration board and reply workflow. |
| `/verify-student` | Authenticated | University-email verification state and OTP flow when provider delivery is configured. |
| `/admin/moderation` | Administrator only | Private report queue and moderation actions. |
| `/community-guidelines` | Public | Community expectations and prohibited behavior. |
| `/privacy` | Public | How public and private data is handled. |
| `/terms` | Public | Platform-use conditions. |

## Trust, safety, and moderation

CampusShowcase treats community operations as a product responsibility, not an afterthought. The implementation provides technical controls, but a public launch should also designate a human moderator and document a response process.

| Safeguard | Current behavior |
|---|---|
| Authentication | OAuth-backed sign-in protects member-only operations. |
| Participation gate | Publishing, voting, saving, commenting, replying, posting teammate requests, and reporting require verified student status. |
| Private reporting | Reports are visible only to administrators; report reasons and contextual details are stored server-side. |
| Abuse resistance | Self-reports and duplicate reports are rejected. |
| Audit context | Target label and preview are preserved with a report, even if the reported item is later removed. |
| Moderation actions | Administrators may review, dismiss, remove, hide, or restore according to target type. |
| Profile visibility | Hiding a profile removes it, its projects, and its teammate posts from public discovery without deleting the account. |

For a broader launch, review [`LAUNCH_READINESS_REPORT.md`](./LAUNCH_READINESS_REPORT.md). The report identifies operational steps such as appointing a moderator, replacing or labeling demo content, defining incident handling, activating inbox confirmation, and adding rate limits.

## University-email verification

The verification flow accepts academic email domains matching `.edu`, `.edu.country`, or `.ac.country`. It is designed to verify **mailbox ownership**, not merely the email format.

When an email provider and sender are configured, the implementation:

1. Validates the academic email address on the server.
2. Sends a six-digit code through the configured provider.
3. Stores only a cryptographic hash of the code.
4. Expires the code after ten minutes.
5. Enforces a one-minute resend delay.
6. Limits confirmation to five attempts.
7. Marks the student verified only after the correct code is confirmed.

Until `RESEND_API_KEY` and `RESEND_FROM_EMAIL` refer to an active provider account and a verified sender domain, delivery remains disabled by design. This avoids false verification and prevents codes from being exposed in logs, the client, or the database.

## Testing and quality checks

Run these checks before opening a pull request, sharing a test deployment, or creating a release.

```bash
pnpm check
pnpm test
pnpm build
```

The test suite covers key validation, authorization, saved-collection behavior, notification presentation, report targets and moderation actions, university-email format and OTP input rules, and provider-delivery configuration. Visual review should still cover public, authenticated, administrator, desktop, and mobile states.

## Deployment

CampusShowcase is currently hosted through the managed project environment at [campusshow-edbwbxgr.manus.space](https://campusshow-edbwbxgr.manus.space). A successful saved release publishes the current version in that environment.

For self-hosting, provision a Node.js-compatible runtime, MySQL/TiDB-compatible database, S3-compatible object storage, OAuth configuration, and all server-side environment variables. Build and run the application with:

```bash
pnpm build
pnpm start
```

Before a public launch, verify that your production OAuth callback URLs, cookie security settings, database migrations, object storage permissions, policy links, administrator role assignment, and email sender configuration are correct.

## Repository structure

```text
client/
  src/
    components/             Reusable navigation, reports, cards, and shadcn/ui primitives
    pages/                  Public, member, verification, and administrator screens
    lib/trpc.ts             Typed tRPC React client
    App.tsx                 Route registration
server/
  routers/showcase.ts       Feature procedures, input validation, and access controls
  db.ts                     Database query and mutation helpers
  verificationEmail.ts      Provider-ready university-email delivery adapter
  *.test.ts                 Vitest coverage
drizzle/
  schema.ts                 Drizzle models, relations, indexes, and enums
  000*.sql                  Generated database migrations
shared/                     Shared application types and constants
ENVIRONMENT.md              Safe environment-variable reference
LAUNCH_READINESS_REPORT.md  Pilot and wider-launch checklist
```

## Contributing

Contributions should preserve the platform's focus on meaningful student work, privacy, and credible community interaction. Before submitting a change, write a clear issue or proposal, keep database changes migration-backed, validate new inputs on the server, add automated tests, and run `pnpm check`, `pnpm test`, and `pnpm build` locally.

Do not introduce fabricated reviews, testimonials, ratings, upvotes, comments, or other user-generated activity. Do not commit secrets, production databases, or private user information. Follow the in-product [Community Guidelines](https://campusshow-edbwbxgr.manus.space/community-guidelines), [Privacy Notice](https://campusshow-edbwbxgr.manus.space/privacy), and [Terms of Service](https://campusshow-edbwbxgr.manus.space/terms).

## License

Add the license you intend to use before distributing the repository publicly. The [MIT License](https://choosealicense.com/licenses/mit/) is a common permissive option, but you should select one that matches your intended collaboration and commercial-use policy.

## References

[1] [React documentation](https://react.dev/learn)  
[2] [Tailwind CSS documentation](https://tailwindcss.com/docs)  
[3] [tRPC documentation](https://trpc.io/docs)  
[4] [Drizzle ORM documentation](https://orm.drizzle.team/docs/overview)  
[5] [Vitest documentation](https://vitest.dev/guide/)  
[6] [Resend documentation](https://resend.com/docs)
