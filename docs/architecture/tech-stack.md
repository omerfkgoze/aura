# Tech Stack

Bu projenin TEKİL teknoloji seçimi tablosu. Tüm development bu exact versiyonları kullanmalı - bu single source of truth'dur.

| Category                    | Technology                                  | Version        | Purpose                                   | Rationale                                                          |
| --------------------------- | ------------------------------------------- | -------------- | ----------------------------------------- | ------------------------------------------------------------------ |
| Frontend Language           | TypeScript                                  | ^5.0.0         | Type-safe mobile development              | Strong typing prevents runtime errors in health data handling      |
| Frontend Framework          | React Native                                | ^0.74.5        | Cross-platform mobile UI                  | Proven solution for iOS/Android with shared codebase               |
| Mobile Development Platform | Expo                                        | SDK 51         | Managed workflow and build system         | Rapid development with OTA updates for health app iterations       |
| UI Component Library        | React Native Elements                       | ^4.0.0         | Consistent design system                  | Material Design compliance with customizable health-focused themes |
| State Management            | Zustand                                     | ^4.5.0         | Lightweight global state                  | Simple API perfect for health data and user session management     |
| Backend Language            | TypeScript                                  | ^5.0.0         | Full-stack type consistency               | Shared types between frontend and Edge Functions                   |
| Backend Framework           | Supabase Edge Functions                     | Deno runtime   | Serverless API endpoints                  | Auto-scaling serverless functions for health data processing       |
| API Style                   | REST + Supabase SDK                         | Supabase v2    | Direct database access + custom endpoints | Combines convenience of direct access with custom business logic   |
| Database                    | PostgreSQL                                  | v15 (Supabase) | Relational health data storage            | ACID compliance critical for health data integrity                 |
| Cache                       | Supabase Edge Cache                         | Built-in       | API response caching                      | Automatic caching for improved mobile performance                  |
| File Storage                | Supabase Storage                            | Built-in       | Profile images and export files           | Integrated with auth for secure health document storage            |
| Authentication              | Supabase Auth                               | Built-in       | User management and security              | Enterprise-grade auth with social login for health apps            |
| Frontend Testing            | Jest + React Native Testing Library         | ^29.0.0        | Component and logic testing               | Standard testing tools for React Native health UI components       |
| Backend Testing             | Deno Test                                   | Built-in       | Edge Function testing                     | Native testing for Supabase Edge Functions                         |
| E2E Testing                 | Detox                                       | ^20.0.0        | Mobile app end-to-end testing             | React Native specific E2E testing for health workflows             |
| Build Tool                  | EAS Build                                   | Latest         | Mobile app compilation                    | Expo's cloud build service for iOS/Android releases                |
| Bundler                     | Metro                                       | ^0.80.0        | React Native bundling                     | Default React Native bundler optimized for mobile                  |
| IaC Tool                    | Supabase CLI                                | ^1.0.0         | Database migrations and deployment        | Version-controlled database schema for health data models          |
| CI/CD                       | GitHub Actions + EAS                        | Latest         | Automated testing and deployment          | Integrated pipeline for mobile app releases                        |
| Monitoring                  | Sentry for React Native                     | ^5.0.0         | Error tracking and performance            | Critical for health app reliability and user experience            |
| Logging                     | Flipper + React Native Logs                 | Latest         | Development debugging                     | Real-time debugging for health data flow and state management      |
| CSS Framework               | React Native StyleSheet + Styled Components | ^6.0.0         | Component styling                         | Native mobile styling with reusable health-themed components       |
