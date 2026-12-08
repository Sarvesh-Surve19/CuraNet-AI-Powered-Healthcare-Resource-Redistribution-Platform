# CuraNet — AI-Powered Healthcare Resource Redistribution Platform

CuraNet is a demo-first, accessibility-minded healthcare resource catalogue and coordination platform for Mumbai and Thane. It helps patients, families, visitors, NGO partners, and CSR teams understand fictional equipment examples, explore public reference information, submit demonstration or Live enquiries, and coordinate verified regional workflows without presenting itself as a marketplace, medical advice service, allocator, referral service, or live inventory system.

> **Important:** Demo catalogue records are fictional and informational. Live enquiries are workflow records, not promises of allocation, partnership, eligibility, funding, inventory, delivery, or medical care. Production readiness still depends on configuring and validating the server, database, OAuth, SMTP, CORS/cookie policy, and authenticated coordinator acceptance flow.

## Highlights

- Public React/Vite catalogue with exactly 30 typed healthcare-equipment demo records.
- Product detail, compare, favourites, request, directory, and protected Live coordinator routes.
- Public directory of 12 research references with official URLs and explicit coverage caveats.
- Demo-versus-Live explanation designed to avoid claims of inventory or partnership.
- Verified coordinator/admin access using Manus OAuth-backed sessions, role checks, and partner-region authorization.
- Durable Live enquiry storage, regional filtering, status updates, and protected CSV/PDF exports.
- Post-commit coordinator notifications through server-only SMTP/Nodemailer routing.
- AI chat, image-generation, map, storage, voice-transcription, and platform integration adapters retained in the server core for supported runtime environments.
- Senior-friendly controls for larger text and higher contrast, with keyboard support and persisted browser preferences.
- Responsive editorial civic-service visual system using warm white, beige, forest green, sage, and charcoal.

## User journeys

### Patients, families, and visitors

1. Browse the fictional catalogue and open product details.
2. Compare or favourite items and review the documented limitations.
3. Submit a client-side demonstration request or a Live enquiry with the required region and contact information.
4. Use the public directory to visit each organisation's official website and confirm current eligibility, geography, services, and availability directly.

### NGO and CSR providers

Providers can explain the demonstration flow, review public references, and—once authenticated, verified, and configured for a permitted region—use the Live dashboard to review incoming enquiries, filter them, update authorized statuses, and export the currently visible authorized set.

## Technology stack

- **Frontend:** React 19, TypeScript, Vite, Wouter, TanStack React Query, tRPC client, React Hook Form, Radix UI, Tailwind CSS, Framer Motion, Recharts, Lucide React.
- **Backend:** Node.js, Express, tRPC, Drizzle ORM, MySQL, Nodemailer, Zod.
- **Authentication and platform services:** Manus OAuth/session foundation, server-side runtime configuration, storage, map, AI/LLM, image, notification, and voice-transcription adapters.
- **Testing and tooling:** Vitest, TypeScript, Prettier, esbuild, Drizzle Kit, pnpm 10.18.
- **Deployment:** Docker/container runtime for the full server application; Netlify configuration for the static frontend shell.

## Project structure

| Area | Purpose |
| --- | --- |
| `client/` | Browser application, public assets, route manifest, catalogue, directory, Live dashboard, and reusable UI components. |
| `server/` | Express/tRPC server, authentication, environment access, database access, Live workflows, notifications, platform adapters, and tests. |
| `shared/` | Types, constants, and shared error definitions used by client and server. |
| `drizzle/` | Database schema, relations, checked-in additive SQL migrations, and migration journal metadata. |
| `scripts/` | Operational export scripts. |
| `patches/` | Package-manager patch files. |
| Root configuration | TypeScript, Vite, Vitest, Drizzle, Docker, Netlify, Prettier, pnpm workspace, and application metadata. |

## Local development

### Requirements

- Node.js compatible with the installed TypeScript/Vite toolchain.
- pnpm 10.18.0 (the version declared in `package.json`).
- A configured database only for server/database workflows; the public demo can run with its typed client data.

### Install and run

```bash
pnpm install
pnpm dev
```

The development server uses port `3000` by default and honors `PORT`. For the static frontend only:

```bash
pnpm dev:static
```

### Scripts

| Command | Purpose |
| --- | --- |
| `pnpm dev` | Start the development server with TypeScript watch mode. |
| `pnpm build` | Build the Vite client and bundle the production server into `dist/`. |
| `pnpm start` | Serve the production server from `dist/index.js`. |
| `pnpm check` | Run TypeScript without emitting files. |
| `pnpm test` | Run the Vitest test suite once. |
| `pnpm format` | Format the repository with Prettier. |
| `pnpm db:migrate` | Apply checked-in Drizzle migrations. |
| `pnpm db:push` | Generate and apply schema changes; inspect the managed schema first. |
| `pnpm export:directory-csv` | Export directory data as CSV. |
| `pnpm build:static` | Build only the static Vite frontend. |

## Runtime configuration

Do not commit secrets. `.env`, local environment files, database files, build outputs, dependency directories, and platform artifacts are ignored by `.gitignore`.

The server may require the following protected runtime values depending on the enabled features:

- `DATABASE_URL` for MySQL/Drizzle operations.
- `MANUS_API_URL`, `MANUS_API_KEY`, `MANUS_PROJECT_ID`, and `MANUS_JWT_SECRET` for platform services and sessions.
- `MANUS_API_BROWSER_KEY` and related public analytics values only through the server's named public configuration allowlist.
- `SMTP_HOST`, `SMTP_PORT` (default `587`), `SMTP_SECURE`, `SMTP_USER`, `SMTP_PASSWORD`, and `SMTP_FROM` for coordinator notifications.
- `LIVE_COORDINATOR_DASHBOARD_URL` or `PUBLIC_APP_URL` for notification links.
- The configured frontend API origin plus the deployment's OAuth callback, CORS, and cookie policy.

Apply `pnpm db:migrate` only after inspecting the target managed schema. This repository intentionally contains no database URL, SMTP credential, production API origin, or other private runtime secret.

## Database and Live operations

`drizzle/schema.ts` and `drizzle/relations.ts` define the application data model. The checked-in migrations include the initial users migration and the additive `live_coordinators` migration. Server procedures enforce authenticated admin/coordinator access, verified partner status, non-empty email, permitted partner regions, bounded input schemas, and rate limits. Notifications are sent only after a successful database insert and only to verified coordinators whose regions match the enquiry.

The Live dashboard supports authorized list and status procedures, region/status filters, and CSV/PDF exports. The exports include escaping, timestamps, filters, confidentiality notices, wrapping, and pagination for the visible authorized set.

## Accessibility and quality status

The public shell provides **Larger text** and **Higher contrast** controls on the catalogue, directory, request, and Live-mode pages. The authenticated dashboard also scales headings, enquiry details, filters, status controls, export actions, and modal content. Controls are keyboard reachable and expose their state through visible styling and `aria-pressed`.

The existing production audit recorded Lighthouse results of Accessibility **100/100**, Best Practices **100/100**, Performance **79/100**, and SEO **91/100** for the deployed public shell. Production Live readiness remains pending until the server-capable host, database, OAuth, SMTP, and authenticated acceptance checks are completed.

## Limitations and responsible-use notes

- This is not a medical advice, diagnosis, treatment, emergency, marketplace, delivery, or live allocation system.
- Catalogue equipment records and Demo examples are explicitly fictional.
- Directory entries are public research references, not evidence of CuraNet registration, partnership, sponsorship, funding, availability, or capacity.
- No organisation phone numbers or email addresses are added; users are directed to official websites.
- No production database migration, coordinator email delivery, or Live acceptance test is claimed complete until the protected runtime checks are performed.

## Documentation and source notes

- `plan.md` records product scope, route and data decisions, visual direction, and the Live coordinator extension.
- `TODO.md` records completed Live operations criteria and the remaining managed deployment and operational acceptance work.
- `DIRECTORY_SOURCES.md` records the public directory research references and cautions.
- `IMAGE_SOURCES.md` records image provenance and asset notes.
- `MOBILE_AUDIT.md` records mobile review findings.
- `Dockerfile`, `netlify.toml`, and `template.json` describe deployment/template integration.

## Complete repository inventory

The following inventory is generated from the committed project contents and is intended to make the repository scope explicit.

### `.dockerignore/`

- `.dockerignore`

### `.gitignore/`

- `.gitignore`

### `.manus-starter-init.json/`

- `.manus-starter-init.json`

### `.prettierignore/`

- `.prettierignore`

### `.prettierrc/`

- `.prettierrc`

### `DIRECTORY_SOURCES.md/`

- `DIRECTORY_SOURCES.md`

### `Dockerfile/`

- `Dockerfile`

### `IMAGE_SOURCES.md/`

- `IMAGE_SOURCES.md`

### `MOBILE_AUDIT.md/`

- `MOBILE_AUDIT.md`

### `TODO.md/`

- `TODO.md`

### `app.config.ts/`

- `app.config.ts`

### `client/`

- `client/index.html`
- `client/public/.gitkeep`
- `client/public/__manus__/debug-collector.js`
- `client/public/brand/curanet-logo.png`
- `client/public/directory.csv`
- `client/public/manus-routes.json`
- `client/public/medical/clinical-care.svg`
- `client/public/medical/live-enquiries.svg`
- `client/public/medical/mobility.svg`
- `client/public/medical/monitoring.svg`
- `client/public/medical/recovery.svg`
- `client/public/medical/web/records/cn-care-006.jpg`
- `client/public/medical/web/records/cn-care-007.jpg`
- `client/public/medical/web/records/cn-care-008.jpg`
- `client/public/medical/web/records/cn-care-009.jpg`
- `client/public/medical/web/records/cn-care-010.jpg`
- `client/public/medical/web/records/cn-home-011.jpg`
- `client/public/medical/web/records/cn-home-012.jpg`
- `client/public/medical/web/records/cn-home-013.jpg`
- `client/public/medical/web/records/cn-home-014.jpg`
- `client/public/medical/web/records/cn-home-015.jpg`
- `client/public/medical/web/records/cn-mob-001.jpg`
- `client/public/medical/web/records/cn-mob-002.jpg`
- `client/public/medical/web/records/cn-mob-003.jpg`
- `client/public/medical/web/records/cn-mob-004.jpg`
- `client/public/medical/web/records/cn-mob-005.jpg`
- `client/public/medical/web/records/cn-mon-021.jpg`
- `client/public/medical/web/records/cn-mon-022.jpg`
- `client/public/medical/web/records/cn-mon-023.jpg`
- `client/public/medical/web/records/cn-mon-024.jpg`
- `client/public/medical/web/records/cn-mon-025.jpg`
- `client/public/medical/web/records/cn-other-026.jpg`
- `client/public/medical/web/records/cn-other-027.jpg`
- `client/public/medical/web/records/cn-other-028.jpg`
- `client/public/medical/web/records/cn-other-029.jpg`
- `client/public/medical/web/records/cn-other-030.jpg`
- `client/public/medical/web/records/cn-rehab-016.jpg`
- `client/public/medical/web/records/cn-rehab-017.jpg`
- `client/public/medical/web/records/cn-rehab-018.jpg`
- `client/public/medical/web/records/cn-rehab-019.jpg`
- `client/public/medical/web/records/cn-rehab-020.jpg`
- `client/public/medical/web/web-blood-pressure-1.jpg`
- `client/public/medical/web/web-blood-pressure-2.jpg`
- `client/public/medical/web/web-care-bed.jpg`
- `client/public/medical/web/web-hospital-bed.jpg`
- `client/public/medical/web/web-hospital-room.jpg`
- `client/public/medical/web/web-mobility-aid.jpg`
- `client/public/medical/web/web-rehab-1.jpg`
- `client/public/medical/web/web-rehab-2.jpg`
- `client/public/medical/web/web-rehab-3.jpg`
- `client/public/medical/web/web-wheelchair-1.jpg`
- `client/public/medical/web/web-wheelchair-2.jpg`
- `client/src/App.tsx`
- `client/src/_core/hooks/useAuth.ts`
- `client/src/components/AIChatBox.tsx`
- `client/src/components/DashboardLayout.tsx`
- `client/src/components/DashboardLayoutSkeleton.tsx`
- `client/src/components/ErrorBoundary.tsx`
- `client/src/components/ManusDialog.tsx`
- `client/src/components/Map.tsx`
- `client/src/components/NGOInquiryModal.tsx`
- `client/src/components/ui/accordion.tsx`
- `client/src/components/ui/alert-dialog.tsx`
- `client/src/components/ui/alert.tsx`
- `client/src/components/ui/aspect-ratio.tsx`
- `client/src/components/ui/avatar.tsx`
- `client/src/components/ui/badge.tsx`
- `client/src/components/ui/breadcrumb.tsx`
- `client/src/components/ui/button-group.tsx`
- `client/src/components/ui/button.tsx`
- `client/src/components/ui/calendar.tsx`
- `client/src/components/ui/card.tsx`
- `client/src/components/ui/carousel.tsx`
- `client/src/components/ui/chart.tsx`
- `client/src/components/ui/checkbox.tsx`
- `client/src/components/ui/collapsible.tsx`
- `client/src/components/ui/command.tsx`
- `client/src/components/ui/context-menu.tsx`
- `client/src/components/ui/dialog.tsx`
- `client/src/components/ui/drawer.tsx`
- `client/src/components/ui/dropdown-menu.tsx`
- `client/src/components/ui/empty.tsx`
- `client/src/components/ui/field.tsx`
- `client/src/components/ui/form.tsx`
- `client/src/components/ui/hover-card.tsx`
- `client/src/components/ui/input-group.tsx`
- `client/src/components/ui/input-otp.tsx`
- `client/src/components/ui/input.tsx`
- `client/src/components/ui/item.tsx`
- `client/src/components/ui/kbd.tsx`
- `client/src/components/ui/label.tsx`
- `client/src/components/ui/menubar.tsx`
- `client/src/components/ui/navigation-menu.tsx`
- `client/src/components/ui/pagination.tsx`
- `client/src/components/ui/popover.tsx`
- `client/src/components/ui/progress.tsx`
- `client/src/components/ui/radio-group.tsx`
- `client/src/components/ui/resizable.tsx`
- `client/src/components/ui/scroll-area.tsx`
- `client/src/components/ui/select.tsx`
- `client/src/components/ui/separator.tsx`
- `client/src/components/ui/sheet.tsx`
- `client/src/components/ui/sidebar.tsx`
- `client/src/components/ui/skeleton.tsx`
- `client/src/components/ui/slider.tsx`
- `client/src/components/ui/sonner.tsx`
- `client/src/components/ui/spinner.tsx`
- `client/src/components/ui/switch.tsx`
- `client/src/components/ui/table.tsx`
- `client/src/components/ui/tabs.tsx`
- `client/src/components/ui/textarea.tsx`
- `client/src/components/ui/toggle-group.tsx`
- `client/src/components/ui/toggle.tsx`
- `client/src/components/ui/tooltip.tsx`
- `client/src/const.ts`
- `client/src/contexts/ThemeContext.tsx`
- `client/src/data/directory.ts`
- `client/src/data/products.ts`
- `client/src/hooks/useComposition.ts`
- `client/src/hooks/useMobile.tsx`
- `client/src/hooks/usePersistFn.ts`
- `client/src/index.css`
- `client/src/lib/exportEnquiries.test.ts`
- `client/src/lib/exportEnquiries.ts`
- `client/src/lib/trpc.ts`
- `client/src/lib/utils.ts`
- `client/src/main.tsx`
- `client/src/pages/ComponentShowcase.tsx`
- `client/src/pages/Home.tsx`
- `client/src/pages/LiveAdminPage.tsx`
- `client/src/pages/NotFound.tsx`
- `client/src/platform.d.ts`

### `components.json/`

- `components.json`

### `drizzle/`

- `drizzle/0000_initial_users.sql`
- `drizzle/0001_live_coordinators.sql`
- `drizzle/meta/0000_snapshot.json`
- `drizzle/meta/_journal.json`
- `drizzle/migrations/.gitkeep`
- `drizzle/relations.ts`
- `drizzle/schema.ts`

### `drizzle.config.ts/`

- `drizzle.config.ts`

### `logo.svg/`

- `logo.svg`

### `netlify.toml/`

- `netlify.toml`

### `package.json/`

- `package.json`

### `patches/`

- `patches/wouter@3.7.1.patch`

### `plan.md/`

- `plan.md`

### `pnpm-lock.yaml/`

- `pnpm-lock.yaml`

### `pnpm-workspace.yaml/`

- `pnpm-workspace.yaml`

### `scripts/`

- `scripts/export-directory-csv.ts`

### `server/`

- `server/_core/context.ts`
- `server/_core/cookies.ts`
- `server/_core/dataApi.ts`
- `server/_core/env.ts`
- `server/_core/heartbeat.ts`
- `server/_core/imageGeneration.ts`
- `server/_core/index.ts`
- `server/_core/llm.ts`
- `server/_core/map.ts`
- `server/_core/notification.ts`
- `server/_core/oauth.ts`
- `server/_core/publicConfig.ts`
- `server/_core/sdk.ts`
- `server/_core/storageProxy.ts`
- `server/_core/systemRouter.ts`
- `server/_core/trpc.ts`
- `server/_core/types/cookie.d.ts`
- `server/_core/types/manusTypes.ts`
- `server/_core/vite.ts`
- `server/_core/voiceTranscription.ts`
- `server/auth.logout.test.ts`
- `server/db.ts`
- `server/live.test.ts`
- `server/liveNotifications.ts`
- `server/platform.test.ts`
- `server/routers.ts`
- `server/storage.ts`

### `shared/`

- `shared/_core/errors.ts`
- `shared/const.ts`
- `shared/types.ts`

### `template.json/`

- `template.json`

### `tsconfig.json/`

- `tsconfig.json`

### `vite.config.ts/`

- `vite.config.ts`

### `vitest.config.ts/`

- `vitest.config.ts`

## License

The project declares the MIT license in `package.json`.
