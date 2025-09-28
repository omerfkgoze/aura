# Components

Architectural patterns, tech stack ve data modellerine göre major logical components tanımlıyorum:

## Mobile App - React Native Frontend

**Responsibility:** User interface, local state management, offline data storage ve real-time sync

**Key Interfaces:**

- Supabase Client SDK for database operations
- AsyncStorage for offline data persistence
- Push notification handlers for cycle reminders
- Calendar component for period visualization

**Dependencies:** Expo SDK, React Native Elements, Zustand state management

**Technology Stack:** React Native 0.74.5, TypeScript, Expo SDK 51, AsyncStorage

## Authentication Service - Supabase Auth

**Responsibility:** User registration, login, session management, social login integration

**Key Interfaces:**

- Email/password authentication endpoints
- Social login providers (Google, Apple)
- JWT token generation and validation
- Password reset workflows

**Dependencies:** Supabase Auth backend, OAuth providers

**Technology Stack:** Supabase Auth with built-in JWT handling

## Data Layer - Supabase PostgreSQL + RLS

**Responsibility:** Persistent health data storage, user data isolation, real-time subscriptions

**Key Interfaces:**

- SQL database tables with Row Level Security
- Real-time subscription channels for data sync
- Database triggers for calculated fields
- Backup and recovery mechanisms

**Dependencies:** PostgreSQL database, Supabase real-time engine

**Technology Stack:** PostgreSQL v15, Supabase RLS policies, real-time subscriptions

## Business Logic - Edge Functions

**Responsibility:** Complex calculations, cycle predictions, pattern analysis, data insights

**Key Interfaces:**

- REST API endpoints for predictions and insights
- Background processing for data analysis
- Integration points for future external APIs
- Custom business rules engine

**Dependencies:** Supabase database, historical cycle data

**Technology Stack:** Deno runtime, TypeScript, Supabase Edge Functions

## Offline Sync Manager - Client-side Component

**Responsibility:** Offline data management, background sync, conflict resolution

**Key Interfaces:**

- Local SQLite storage via AsyncStorage
- Sync queue management for offline operations
- Network state monitoring
- Data conflict resolution algorithms

**Dependencies:** Mobile app, Supabase client SDK, device storage

**Technology Stack:** React Native AsyncStorage, Supabase real-time, custom sync logic

## Push Notification Service - Expo Notifications

**Responsibility:** Cycle reminders, prediction alerts, health insights delivery

**Key Interfaces:**

- Push notification scheduling
- User notification preferences
- Deep linking for notification actions
- Background notification handling

**Dependencies:** Expo push service, Supabase triggers

**Technology Stack:** Expo Notifications, Supabase Edge Functions for triggers
