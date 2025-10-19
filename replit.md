# Overview

This is a **Turborepo monorepo** containing both a Next.js 15 web application and an Expo 54 mobile application with shared TypeScript and ESLint configurations. The web app is a full-featured SaaS starter kit with authentication, payments, and blog capabilities, while the mobile app provides a cross-platform React Native foundation using Expo Router for navigation.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Monorepo Structure

**Build System**: Turborepo orchestrates the monorepo with parallel task execution and caching. The repository uses npm workspaces to manage dependencies across apps and shared packages.

**Workspace Organization**:
- `apps/web`: Next.js web application
- `apps/mobile`: Expo mobile application  
- `packages/typescript-config`: Shared TypeScript configurations (base, Next.js, React Native)
- `packages/eslint-config`: Shared ESLint configurations

**Rationale**: Turborepo enables fast builds through intelligent caching and parallel execution while sharing common configurations reduces duplication and ensures consistency across applications.

## Web Application (Next.js 15)

**Framework**: Next.js 15 with App Router, React 19, and TypeScript. The application runs on port 5000 for Replit compatibility.

**Authentication Architecture**: NextAuth.js (v4.24.11) with multiple provider support:
- Credentials provider with bcrypt password hashing
- OAuth providers (Google, GitHub)
- Magic link email authentication
- Prisma adapter for session/user storage

**Database Layer**: Prisma ORM with PostgreSQL. The schema includes NextAuth tables (users, accounts, sessions, verification tokens) following the NextAuth adapter pattern.

**Rationale**: NextAuth provides production-ready authentication with minimal configuration. Prisma offers type-safe database queries and seamless integration with NextAuth through the official adapter.

**Payment Integration**: Stripe checkout sessions for subscription-based payments with three pricing tiers (Basic, Premium, Business).

**Content Management**: MDX-based blog system using:
- `gray-matter` for frontmatter parsing
- `remark` and `remark-html` for markdown processing
- File-based content storage in `markdown/blogs`
- Prism.js for code syntax highlighting

**Styling**: Tailwind CSS with custom configuration, dark mode support via `next-themes`, and the TailGrids component library.

**Rationale**: File-based MDX allows version-controlled content without a CMS dependency. Tailwind provides utility-first styling with excellent developer experience.

## Mobile Application (Expo 54)

**Framework**: Expo 54 with React Native 0.81, React 19, and Expo Router for file-based navigation.

**Navigation**: Expo Router (v4.0) provides type-safe, file-based routing similar to Next.js App Router.

**Architecture Decisions**:
- New Architecture enabled (`newArchEnabled: true`) for improved performance
- Typed routes for compile-time route validation
- Cross-platform support (iOS, Android, Web)

**Rationale**: Expo simplifies React Native development with managed workflow, over-the-air updates, and extensive native module support. Expo Router provides familiar patterns for developers transitioning from Next.js.

## Shared Configurations

**TypeScript Configurations**:
- `base.json`: Common compiler options (ES2022 target, strict mode, ESNext modules)
- `nextjs.json`: Extends base with DOM libs, JSX preserve, Next.js plugin
- `react-native.json`: Extends base with react-native JSX, node module resolution

**ESLint Configurations**:
- `next.js`: Next.js core web vitals + Prettier
- `react-native.js`: Expo config + Prettier

**Rationale**: Centralized configurations ensure consistency and reduce maintenance. Each app extends the base config with framework-specific overrides.

## Build & Development Workflow

**Task Orchestration**: Turborepo manages `dev`, `build`, `lint`, and `clean` tasks with dependency graph awareness.

**Development Servers**:
- Web: `next dev -p 5000 -H 0.0.0.0` (accessible on all network interfaces)
- Mobile: `expo start` with platform-specific commands

**Build Process**:
- Web: Prisma generation → Next.js build
- Mobile: Expo build with EAS (Expo Application Services)

**Rationale**: Turborepo's caching and parallel execution significantly speeds up development and CI/CD pipelines.

# External Dependencies

## Database

**PostgreSQL** via Prisma ORM (v5.11.0). The database schema supports NextAuth authentication with tables for users, accounts, sessions, and verification tokens.

## Authentication Services

**NextAuth.js** integrates with:
- OAuth providers: Google, GitHub (credentials stored in environment variables)
- Email provider: Nodemailer with SMTP configuration

## Payment Processing

**Stripe** (v14.7.0) handles subscription payments. Price IDs are stored in `pricingData.ts` and correspond to Stripe dashboard products.

## Email Service

**Nodemailer** (v6.9.12) sends transactional emails (magic links, password resets) via configured SMTP server.

## Third-Party Libraries

**UI Components**: TailGrids component library for pre-built sections
**Styling**: Tailwind CSS with autoprefixer and PostCSS
**Date Handling**: date-fns for date formatting
**Validation**: Custom email validation utility
**Notifications**: react-hot-toast for user feedback

## Development Tools

**Code Quality**: ESLint + Prettier with Tailwind plugin for class sorting
**Type Safety**: TypeScript 5.3+ across all packages
**Build Tool**: Turborepo 2.3+ for monorepo orchestration

## Environment Variables Required

- `DATABASE_URL`: PostgreSQL connection string
- `NEXTAUTH_SECRET`: NextAuth session encryption key
- `NEXTAUTH_URL`: Application base URL
- `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`: Google OAuth
- `GITHUB_ID`, `GITHUB_SECRET`: GitHub OAuth  
- `EMAIL_SERVER_*`: SMTP configuration (host, port, user, password)
- `EMAIL_FROM`: Sender email address
- `STRIPE_SECRET_KEY`: Stripe API key
- `SITE_URL`: Base URL for Stripe redirects