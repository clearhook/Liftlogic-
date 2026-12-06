# ClearHook / LiftLogic

ClearHook is a workflow companion for crane hire, lifting, construction, mining, and industrial-safety teams.

It helps connect:

- Crane and crew scheduling
- Private team chat and handovers
- Employee timesheets with multiple job entries
- Digital SWMS, permits, and forms
- Client and job records
- Equipment registers, inspections, and corrective actions
- Weather and outrigger recheck prompts
- Lift-planning workflow records
- Subscription access and billing
- Multilingual public marketing funnels

## Important safety boundary

ClearHook supports workflow coordination and record-keeping. It does not:

- Approve or certify lifts
- Calculate crane capacity or replace load charts
- Replace engineers, competent persons, supervisors, employers, or site controls
- Establish legal compliance
- Authorise work
- Calculate payroll
- Guarantee safety or prevent incidents or equipment damage

Users must continue to follow approved lift plans, manufacturer information, SWMS, permits, WHS requirements, site procedures, payroll processes, and competent-person review.

## Technology

This is a full-stack TypeScript application using:

- React
- Vite
- TypeScript
- Express
- tRPC
- Drizzle ORM
- MySQL/TiDB-compatible database
- Manus authentication
- S3-compatible private file storage
- Stripe-hosted subscriptions and billing portal
- Vitest
- PWA and mobile support

## Project structure

```text
client/              React frontend
client/src/pages/    Application pages and public funnels
client/src/components Shared UI components
client/src/lib/      Client-side helpers and tracking
server/              Express, tRPC, billing, and database procedures
drizzle/             Database schema and migrations
shared/              Shared types and constants
mobile/              Native Android and Google Play integration sources
