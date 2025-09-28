# Technical Assumptions

## Repository Structure: Monorepo

Single repository containing both mobile app code and backend services for simplified development and deployment coordination.

## Service Architecture

**CRITICAL DECISION:** Serverless architecture using Supabase as the backend service, leveraging Supabase Edge Functions for API endpoints, managed authentication, PostgreSQL database, and real-time subscriptions. This approach supports MVP rapid development while maintaining scalability for future growth.

## Testing Requirements

**CRITICAL DECISION:** Unit + Integration testing approach with automated testing for core business logic, API endpoints, and critical user workflows. Manual testing convenience methods for UI/UX validation during development phases using Expo Go.

## Additional Technical Assumptions and Requests

- **Mobile Framework**: Expo + React Native for streamlined cross-platform development with simplified build processes
- **Backend Services**: Supabase for managed authentication, PostgreSQL database, real-time subscriptions, edge functions, and cloud storage
- **Development Workflow**: Expo Go for rapid testing during development, EAS Build for production builds
- **Deployment**: EAS Build and EAS Submit for automated App Store and Google Play Store distribution
- **Over-the-Air Updates**: EAS Update for seamless app updates without App Store approval
- **State Management**: Zustand or React Context for lightweight state management across the application
- **UI Component Library**: NativeBase or React Native Elements for consistent design system implementation
- **Calendar Library**: React Native Calendars for period tracking and cycle visualization
- **Database**: Supabase PostgreSQL with Row Level Security (RLS) for secure data access patterns
- **Authentication**: Supabase Auth with social login integration (Google, Apple) plus email/password authentication
- **Real-time Features**: Supabase real-time subscriptions for live data synchronization across devices
- **Push Notifications**: Expo Notifications integrated with Supabase triggers for cycle reminders and insights
- **Offline Support**: Supabase client libraries with local storage for offline-first architecture
