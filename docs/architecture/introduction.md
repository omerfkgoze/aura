# Introduction

This document outlines the complete fullstack architecture for Aura, including backend systems, frontend implementation, and their integration. It serves as the single source of truth for AI-driven development, ensuring consistency across the entire technology stack.

This unified approach combines what would traditionally be separate backend and frontend architecture documents, streamlining the development process for modern fullstack applications where these concerns are increasingly intertwined.

## Starter Template or Existing Project

**Expo + Supabase Starter Template**

This project is based on the Expo + Supabase starter template pattern, which provides:

- Pre-configured Expo React Native setup with TypeScript
- Supabase integration for authentication, database, and real-time features
- EAS Build configuration for iOS and Android
- Best practice folder structure for mobile development

**Architectural Decisions Already Made:**

- Mobile-first approach with React Native
- Supabase as Backend-as-a-Service platform
- TypeScript for type safety across the stack
- EAS Build for deployment pipeline

**Constraints Imposed:**

- Must work within Expo managed workflow limitations
- Supabase feature set defines backend capabilities
- Mobile platform requirements (iOS/Android app store guidelines)

## Change Log

| Date       | Version | Description                   | Author              |
| ---------- | ------- | ----------------------------- | ------------------- |
| 2025-09-27 | v1.0    | Initial architecture document | Winston (Architect) |
