# Planix

Team workspace and project management platform with dashboards, client portal, messaging, and Supabase auth.

## Overview

Planix is a Next.js App Router application for managing workspaces, projects, clients, and people. Users select a workspace, complete onboarding, then work from a dashboard with time tracking, productivity and urgent-task cards, recent activity, and notifications. The app covers client and admin roles (super-admin shell), direct and channel messaging, profile and settings, alerts, and full auth (login, signup, forgot/reset password) backed by Supabase with PostgreSQL.

## Tech Stack

- Next.js 16
- React 19
- TypeScript
- Tailwind CSS 4
- Supabase (SSR + supabase-js)
- PostgreSQL (pg)
- Nodemailer
- Recharts
- lucide-react

## Features

- Workspace selection and onboarding flow (`app/select-workspace`, `app/onboarding`)
- Dashboard with time tracker, productivity, urgent tasks, and recent activity panels (`src/components/dashboard`)
- Projects and clients management pages
- People directory and profile pages
- Messages and chat UIs (`src/components/chats`)
- Client portal and admin area with super-admin shell (`src/components/admin`)
- Notifications and alerts pages
- Auth with password reset flows, email delivery via Nodemailer
- FAQ, settings, and role-based access

## Getting Started

Requires Supabase credentials configured for auth and database access.

```bash
npm install
npm run dev            # next dev --webpack
npm run build
npm run typecheck
```

## Project Structure

```
app/          routes: dashboard, projects, clients, people, messages, portal, admin, alerts, auth, onboarding, settings, profile
src/
  components/ dashboard, chats, clients, projects, admin, auth, settings, ui
  data/       data modules
  lib/        utilities
scripts/      tooling
docs/         design-system notes
public/       static assets
```
