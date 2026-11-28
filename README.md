# PulseCRM — Working Web Pages Bundle

This package contains the connected, zero-dependency working web pages for **PulseCRM** (Founding 50 Beta → 2028 Launch), plus the production Supabase PostgreSQL schema.

## Files Included

1. **`index.html`** — Flagship SaaS Landing Page
   - Sticky navbar with synced **₹ INR / $ USD** currency toggle
   - **8-Tab Interactive Features Hub** (Pipeline Kanban, AI Copilot, WhatsApp/Email Inbox, Contacts + JSONB Fields, Workflow Simulator, Analytics, API/Webhooks, Security/DPDP + Mobile Companion)
   - **5 Industry Blueprint Tabs**, Dynamic Monthly/Annual Pricing + Comparison Matrix, 2027–2028 Roadmap, and persistent **Founding 50 Charter Modal**
2. **`login.html`** — Sign In & Founding 50 Workspace Creation
   - Supports Sign In, Create Beta Workspace (`FOUNDING50`), and 1-click Demo User entry into `app.html`
3. **`app.html`** — Full Interactive CRM Workspace
   - **Dashboard**: Live KPIs, Stage Revenue Bars, Upcoming Tasks, Activity Feed
   - **Deal Pipeline**: 5-stage drag-and-drop Kanban board with weighted revenue forecast
   - **Contacts**: Search, status filters, CSV Import (file or paste with duplicate check), and CSV Export
   - **Tasks & Follow-Ups**: Open/Completed filters and quick completion
   - **AI Capture**: Extract structured Deal, Contact, and Task from raw WhatsApp/Email text and commit directly into the live CRM
   - **360° Slide-Over Drawer**: Edit core fields, add/delete dynamic JSONB custom fields, log Timeline activities, or erase records (DPDP logged)
   - **`Cmd+K` / `Ctrl+K`** global command palette + `localStorage` persistence + JSON backup & Demo Reset
4. **`shared.css`** — Clean, fast, zero-CDN design system shared across all pages
5. **`supabase-schema.sql`** — Production multi-tenant PostgreSQL + `pgvector` + Row-Level Security + India DPDP audit log schema

## How to Run Locally

1. Unzip `pulsecrm-work-pages.zip`.
2. Double-click **`index.html`** to open it in Chrome, Edge, or Safari (works completely offline — no build tools required).
3. Click **"Live Workspace →"** or **"Sign In"** to move seamlessly between `index.html`, `login.html`, and `app.html`.

## How to Deploy Live (Vercel — 2 Minutes)

1. Push the unzipped folder to a GitHub repository.
2. Import the repo in Vercel (Framework Preset: **Other** / Static Site).
3. Deploy — your Founding 50 landing page (`/`), login (`/login.html`), and CRM workspace (`/app.html`) are immediately live on HTTPS.
4. When ready for multi-user persistence, run **`supabase-schema.sql`** inside your Supabase SQL Editor and swap `localStorage` calls for `@supabase/supabase-js`.
