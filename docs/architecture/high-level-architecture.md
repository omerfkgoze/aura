# High Level Architecture

## Technical Summary

Aura, Expo React Native frontend ve Supabase backend kullanarak Jamstack/Serverless hibrit mimarisiyle geliştirilmiş mobil-first sağlık tracking uygulamasıdır. Frontend React Native ile cross-platform mobil uygulama, backend Supabase Edge Functions ile serverless API'lar ve PostgreSQL veritabanı kullanır. Ana entegrasyon noktaları Supabase client SDK üzerinden real-time data sync, otomatik authentication flow ve offline-first data management'tır. EAS Build ve Supabase infrastructure üzerinde deploy edilir. Bu mimari PRD'deki hızlı MVP development, cross-platform compatibility ve scalable health data management gereksinimlerini karşılar.

## Platform and Infrastructure Choice

**Platform Comparison:**

1. **Expo + Supabase (Recommended)**:
   - Pros: Rapid mobile development, managed auth/database, real-time features, cost-effective for MVP
   - Cons: Vendor lock-in risk, limited custom native modules
2. **AWS Full Stack (Alternative)**:

   - Pros: Enterprise scale, full control, extensive services
   - Cons: Complex setup, higher initial costs, longer development time

3. **Firebase + React Native (Alternative)**:
   - Pros: Google ecosystem, strong real-time features
   - Cons: Limited SQL capabilities, pricing concerns at scale

**Recommendation:** Expo + Supabase provides optimal balance for MVP requirements with future scalability.

**Platform:** Expo + Supabase
**Key Services:** Expo managed workflow, Supabase Auth, PostgreSQL, Edge Functions, Real-time subscriptions, Storage
**Deployment Host and Regions:** EAS Build (global), Supabase (US East/EU West regions)

## Repository Structure

**Structure:** Monorepo with separate mobile app and shared packages
**Monorepo Tool:** npm workspaces (built into Expo)
**Package Organization:** Single mobile app with shared types/utilities packages for future web extension

## High Level Architecture Diagram

```mermaid
graph TD
    A[Mobile App - Expo] --> B[Supabase Client SDK]
    B --> C[Supabase Auth]
    B --> D[Supabase Database - PostgreSQL]
    B --> E[Supabase Edge Functions]
    B --> F[Supabase Storage]
    B --> G[Supabase Real-time]

    A --> H[EAS Build]
    H --> I[App Stores - iOS/Android]

    J[Push Notifications] --> A
    K[Offline Storage - AsyncStorage] --> A

    E --> L[External APIs - Future]
    D --> M[Row Level Security]
```

## Architectural Patterns

- **Jamstack Architecture:** Static mobile app with serverless APIs - _Rationale:_ Optimal performance and offline capabilities for mobile health tracking
- **Offline-First Pattern:** Local data storage with background sync - _Rationale:_ Critical for health data reliability and user experience
- **Real-time Sync Pattern:** Supabase real-time subscriptions - _Rationale:_ Multi-device data consistency for health tracking
- **Row Level Security Pattern:** Database-level user data isolation - _Rationale:_ Essential for health data privacy and security
- **Component-Based UI:** Reusable React Native components with TypeScript - _Rationale:_ Maintainability and consistency across mobile screens
