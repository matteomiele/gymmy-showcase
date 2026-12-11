<p align="center">
  <img src="assets/brand/logo.svg" alt="Gymmi" width="180">
</p>

<h3 align="center">A white-label coaching platform for independent personal trainers</h3>

<p align="center">
  Product design, design system and full-stack build by <a href="https://studiomiele.design">Studio Miele</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-private_beta-FF6B1F" alt="Status: private beta">
  <img src="https://img.shields.io/badge/release-v0.0.16-181818" alt="Release v0.0.16">
  <img src="https://img.shields.io/badge/languages-IT_%7C_EN-181818" alt="Languages: Italian and English">
  <img src="https://img.shields.io/badge/source-private-181818" alt="Source: private">
</p>

![Gymmi](assets/hero.png)

> **This is a showcase repository.** It holds the case study, screenshots and stack of the product.
> The source code lives in a private repository, as Gymmi is sold to trainers as a service.

---

## Contents

- [The problem](#the-problem)
- [What Gymmi does](#what-gymmi-does)
- [White-label: where it stands today](#white-label-where-it-stands-today)
- [Screens](#screens)
- [Design system](#design-system)
- [Tech stack](#tech-stack)
- [Architecture](#architecture)
- [Security and data](#security-and-data)
- [How it was built](#how-it-was-built)
- [Roadmap](#roadmap)
- [Credits](#credits)

---

## The problem

Most independent personal trainers run their business on WhatsApp.
Programmes travel as PDFs. Food plans get lost in long chats. Weight and check photos arrive at random hours.
Payments and remaining sessions sit in the trainer's head or in a spreadsheet.

The first trainer on Gymmi works in Naples with around 40 clients.
He wanted one place for programmes, food plans, progress and support requests, without losing the personal tone of his coaching.

## What Gymmi does

### For clients

- **Credits, not subscriptions.** One credit buys one 4-week programme. Packs of 1, 3, 6 and 12 credits show the saving per pack.
- **One-tap requests.** A client with credits asks for the next programme in one step. Without credits, the top-up modal opens.
- **Weekly check-ins.** Weight and check photos per week, with a hand-built weight chart.
- **Support requests** with a video of the exercise, compressed in the browser before upload.
- **Monthly leaderboard** with a three-step podium to keep clients consistent.
- **Personal cover** for each programme, from the client's own photos or from Unsplash.
- **Bilingual interface.** Italian by default, English per user.

### For the trainer

- **Kanban board** for every request: Payment → To do → Q.A. → Done → Archive.
- **Dashboard** with greeting, local weather and the list of programmes to deliver.
- **Client records** with health notes, food plan and private notes the client never sees.
- **Credit ledger** with every top-up and every credit spent, traceable line by line.
- **Automatic rules.** A daily job handles grace periods, reminders 7 days before a programme ends and lost credits after inactivity.
- **Email and in-app notifications**, grouped and rate-limited per request.

## White-label: where it stands today

To be clear about the current state:

| | Today | Next |
|---|---|---|
| Trainers | One trainer, one instance | Several trainers on one build and one database |
| Brand | Name, logo and colours in one config file and one token file | Brand per trainer, read at runtime |
| Domain | Staging on a Studio Miele subdomain | Own domain per trainer |
| Data | Row Level Security per client | Tenant isolation on every table, with cross-access tests |

The brand was never hard-coded. Every component reads the name from config and every colour from a design token.
Multi-tenancy is planned after the staging test with the first trainer.

## Screens

> Screens use demo data. No real client appears in this repository.

### Desktop

| Public homepage | Client home |
|---|---|
| ![Public homepage](assets/screens/desktop/01-homepage.png) | ![Client home](assets/screens/desktop/02-client-home.png) |
| **Programme page** | **Trainer dashboard** |
| ![Programme page](assets/screens/desktop/03-programme.png) | ![Trainer dashboard](assets/screens/desktop/04-trainer-dashboard.png) |
| **Trainer Kanban** | **Credits top-up** |
| ![Trainer Kanban](assets/screens/desktop/05-trainer-kanban.png) | ![Credits top-up](assets/screens/desktop/06-credits-top-up.png) |

### Mobile

| Login | Client home | Programme | Requests |
|---|---|---|---|
| ![Login](assets/screens/mobile/01-login.png) | ![Client home](assets/screens/mobile/02-client-home.png) | ![Programme](assets/screens/mobile/03-programme.png) | ![Requests](assets/screens/mobile/04-requests.png) |

## Design system

The interface starts in Figma and stays in sync with the code.

- **Variables first.** Colour, spacing and radius collections in a Figma library become `tokens.css`, mapped into Tailwind with `@theme`. The components never carry a raw hex value.
- **One Figma component, one React component.** 31 UI components in `components/ui`, each matched to its Figma twin.
- **A living catalogue.** A `/dev` area shows every token and component variant next to the Figma library, in the same order.
- **Restraint with colour.** Orange marks only what the client still has to do, plus the "today" marker. One orange element per card at most.
- **Type.** Geist for text and UI, Geist Mono for numbers, dates and metadata.
- **Motion.** Short presets in one file, spring physics with Motion, full respect for `prefers-reduced-motion`.

| Tokens | Components |
|---|---|
| ![Tokens](assets/design-system/tokens.png) | ![Components](assets/design-system/components.png) |

## Tech stack

### Frontend

![React](https://img.shields.io/badge/React_19-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_4-06B6D4?logo=tailwindcss&logoColor=white)
![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-000000?logo=shadcnui&logoColor=white)
![Radix UI](https://img.shields.io/badge/Radix_UI-161618?logo=radixui&logoColor=white)
![Motion](https://img.shields.io/badge/Motion-0055FF?logo=framer&logoColor=white)
![React Router](https://img.shields.io/badge/React_Router-CA4245?logo=reactrouter&logoColor=white)
![TanStack Query](https://img.shields.io/badge/TanStack_Query-FF4154?logo=reactquery&logoColor=white)
![React Hook Form](https://img.shields.io/badge/React_Hook_Form-EC5990?logo=reacthookform&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3E67B1?logo=zod&logoColor=white)
![Lucide](https://img.shields.io/badge/Lucide-F56565?logo=lucide&logoColor=white)

### Backend

![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Deno](https://img.shields.io/badge/Edge_Functions_(Deno)-000000?logo=deno&logoColor=white)
![Resend](https://img.shields.io/badge/Resend-000000?logo=resend&logoColor=white)

### Services, hosting and tooling

![Unsplash](https://img.shields.io/badge/Unsplash_API-000000?logo=unsplash&logoColor=white)
![Open-Meteo](https://img.shields.io/badge/Open--Meteo-2B6CB0)
![BigDataCloud](https://img.shields.io/badge/BigDataCloud-1A365D)
![Hostinger](https://img.shields.io/badge/Hostinger-673DE6?logo=hostinger&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)
![Oxlint](https://img.shields.io/badge/Oxlint-1E1E1E)
![Figma](https://img.shields.io/badge/Figma-F24E1E?logo=figma&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?logo=anthropic&logoColor=white)

### What each piece does

| Layer | Choice | Role |
|---|---|---|
| App | React 19, Vite, TypeScript | Static single-page app, ready to wrap as a phone app later |
| Styling | Tailwind CSS 4, shadcn/ui, Radix | Components rebuilt on the Figma design system |
| Motion | Motion, Lenis | Spring presets in the app, smooth scroll on the public homepage |
| Data | supabase-js, TanStack Query | Typed queries and cache |
| Forms | React Hook Form, Zod | Validation shared by every form |
| Dates and numbers | date-fns, `Intl` | Locale from one config file, for Italian and English |
| Video | Mediabunny | Exercise videos compressed in the browser before upload |
| Charts | Hand-built SVG | No chart library, colours from tokens, a lighter bundle |
| Database | Supabase Postgres | 41 versioned migrations, Row Level Security on every table |
| Server logic | Postgres functions, 4 Edge Functions | Invites, credits, deliveries, covers, email queue, video clean-up |
| Scheduled jobs | pg_cron | Daily check of grace periods, reminders and lost credits |
| Email | Resend | Transactional email from a queue, at most one per request every 30 minutes |
| Storage | Supabase Storage | Private buckets, short-lived signed URLs, images compressed and stripped of EXIF |
| External APIs | Unsplash, Open-Meteo, BigDataCloud | Programme covers, weather and location on the trainer dashboard |
| Deploy | GitHub Actions → Hostinger (FTPS) | A `v*` tag builds and publishes the frontend |
| Quality | Oxlint, `tsc`, a docs check script | Run before every commit |

## Architecture

```mermaid
flowchart LR
  subgraph Browser
    SPA["React SPA<br/>Vite · Tailwind · TanStack Query"]
  end

  subgraph Hostinger
    Static["Static build<br/>deployed on v* tags"]
  end

  subgraph Supabase
    Auth["Auth<br/>role in JWT app_metadata"]
    DB[("Postgres<br/>RLS · credit ledger")]
    RPC["SQL functions<br/>credits · deliveries · pause"]
    Edge["Edge Functions<br/>account · email · copertine · cleanup-videos"]
    Storage["Storage<br/>private buckets"]
    Cron["pg_cron<br/>daily maintenance"]
  end

  Resend["Resend<br/>email"]
  Unsplash["Unsplash API"]
  Weather["Open-Meteo<br/>BigDataCloud"]

  Static --> SPA
  SPA --> Auth
  SPA -->|"queries under RLS"| DB
  SPA -->|"rpc"| RPC
  SPA --> Edge
  SPA -->|"signed URLs"| Storage
  SPA --> Weather
  RPC --> DB
  Cron --> RPC
  Edge --> DB
  Edge --> Resend
  Edge --> Unsplash
```

## Security and data

Gymmi stores health data, so the rules come before the features.

- **Row Level Security on every table from day one.** A client reads and writes only their own rows. The trainer role reads everything.
- **The role lives in the token** (`app_metadata`), never in a table a user can edit.
- **Credits come from a ledger.** Every top-up and every spent credit is a row. The balance is computed, never stored in an editable field.
- **Sensitive actions never run as a plain update from the browser.** Invites, payments, credits, deliveries and account deletion go through SQL functions or Edge Functions.
- **The secret key exists only inside Edge Functions.** The frontend ships with the publishable key alone.
- **Health data never leaves the platform.** No health detail appears in emails, logs or notifications, only a link back to the app.
- **Private notes stay private.** The database filters the trainer's notes before they reach the client.
- **Files stay private.** Every bucket is private, every file sits in the owner's folder, and links expire after a short time.

## How it was built

Gymmi is my first product built end to end with an AI coding agent.
I worked as product designer, design system owner and tech lead. Claude Code wrote most of the code under rules I set.

- **Specification first.** One product spec holds every rule, flow and screen. When the code and the spec disagree, the spec wins or gets updated.
- **Architecture Decision Records.** 15 ADRs explain why the code looks the way it does, from the static SPA to the email queue.
- **One place per piece of information.** A handover file for the current state, a page per app area, a changelog per release and GitHub Issues for bugs and ideas.
- **Figma and code in both directions.** New tokens added in code go back into the Figma library, and the library publishes to the app.
- **Small releases.** 16 tagged releases from the first commit to the public homepage, each one tested in the browser at 1440 px and 390 px.

## Roadmap

- [x] Client area, trainer area, Kanban, credits and notifications
- [x] English interface per user
- [x] Public homepage in Italian and English
- [ ] Staging test with the first trainer and real clients
- [ ] Multi-tenant platform for several trainers
- [ ] Online payments for clients
- [ ] Phone app (iOS and Android)

## Credits

Product design, design system and development by **Matteo Miele**, [Studio Miele](https://studiomiele.design).
Built with [Claude Code](https://claude.com/claude-code).

Want Gymmi for your coaching business, or want to talk about the project? Write to [matteo@studiomiele.design](mailto:matteo@studiomiele.design).

---

<sub>© 2026 Matteo Miele · Studio Miele. All rights reserved. Screenshots and text in this repository may not be reused without permission.</sub>
