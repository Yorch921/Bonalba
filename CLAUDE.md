# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build & Development Commands

```bash
npm install    # Install dependencies
npm run dev    # Start development server (Vite)
npm run build  # Production build
```

**Note:** If you change `.env` variables, restart the dev server.

## Architecture Overview

This is a **Restaurant Management App** built with React 18 + Vite + TypeScript, using Supabase as the backend.

### Directory Structure

```
src/
├── app/
│   ├── components/         # Page and feature components
│   │   ├── admin/          # Admin-only components (users, equipment, exams, messages)
│   │   ├── ui/             # Shared UI library (Radix UI + shadcn style)
│   │   ├── Dashboard.tsx   # Main tabbed interface (hub of the app)
│   │   └── [Feature].tsx   # Checklists, Incidencias, APPCC, Historico, etc.
│   └── App.tsx             # Router configuration + route guards
├── auth/                   # Authentication layer
│   ├── AuthContext.tsx     # React Context for user state + useAuth hook
│   ├── apiAuth.ts          # Authenticated API calls (apiFetchAuth)
│   ├── token.ts            # Token persistence (localStorage)
│   ├── rbac.ts             # Role-based access control definitions
│   ├── RequireRole.tsx     # Route guard component
│   └── authEvents.ts       # Global logout event bus for 401 handling
├── lib/
│   ├── api.ts              # Base HTTP client (apiFetch)
│   └── normalizeError.ts   # Error standardization
├── services/
│   └── authServices.ts     # Auth-specific API calls
└── components/
    └── PageState.tsx       # Loading/error/success UI wrapper
```

### Key Architectural Patterns

**Authentication Flow:**
- `AuthContext` provides user state via `useAuth()` hook
- Token stored in localStorage (`bonalba_access_token`)
- On app mount, `refreshMe()` validates session via `/auth/me`
- 401 responses trigger global logout via `AUTH_LOGOUT_EVENT`

**API Integration:**
- Base URL configured in `VITE_API_BASE` env variable (Supabase Functions)
- `apiFetch()` in `src/lib/api.ts` - base HTTP client with error handling
- `apiFetchAuth()` in `src/auth/apiAuth.ts` - adds Bearer token + toast notifications

**Role-Based Access Control:**
- Roles: `admin`, `encargado`, `empleado`
- Sections: `common`, `admin`, `manager`, `staff`
- `rbac.ts` maps roles to permitted sections
- `RequireRole` component guards protected routes

**Component Pattern:**
- Feature components use local `useState` for data/loading/error
- Wrap content in `PageState` for consistent loading/error UI
- Fetch data on mount, display via shadcn-style UI components

### Routing

- `/login` - Public (redirects to dashboard if authenticated)
- `/` - Protected Dashboard with tabbed interface
- Dashboard tabs: Checklists, Incidencias, APPCC, Histórico, Exámenes, Mensajes, Admin (admin only)

### UI Components

Located in `src/app/components/ui/` - a comprehensive library based on Radix UI primitives with Tailwind CSS styling. Import path alias: `@` maps to `src/`.

### Environment Variables

Required in `.env`:
- `VITE_API_BASE` - Supabase Functions endpoint URL
