# Epic 1: Foundation & Authentication

**Epic Goal:** Establish the foundational infrastructure for Aura by setting up Expo + Supabase architecture, implementing secure user authentication, and providing basic user profile management with stylish interface foundation. This epic delivers a working authentication system and welcome experience that users can immediately use to register, login, and begin their health tracking journey.

## Story 1.1: Project Setup and Infrastructure

As a developer,
I want to initialize the Expo + Supabase project structure with CI/CD pipeline,
so that we have a solid foundation for rapid MVP development.

**Acceptance Criteria:**

1. Expo React Native project initialized with TypeScript configuration
2. Supabase project created with PostgreSQL database and authentication configured
3. Environment variables properly configured for development and production
4. Basic folder structure established following React Native best practices
5. EAS Build configuration set up for iOS and Android builds
6. GitHub Actions CI/CD pipeline configured for automated testing and deployment
7. Basic design system components (colors, typography, spacing) established for stylish interface foundation

**Implementation Details:**

**Key Commands:**

```bash
npx create-expo-app aura --template tabs
npm install @supabase/supabase-js
npm install @react-native-async-storage/async-storage
```

**Environment Setup:**

```typescript
// .env.example
EXPO_PUBLIC_SUPABASE_URL = your_supabase_url;
EXPO_PUBLIC_SUPABASE_ANON_KEY = your_anon_key;
```

**Core Structure:**

- `apps/mobile/src/` - React Native app
- `packages/shared/types/` - Shared TypeScript types
- `supabase/` - Database migrations and functions

**CI/CD Pipeline:**

- GitHub Actions for automated testing
- EAS Build for iOS/Android builds
- Supabase CLI for database deployments

**Design Tokens:**

```typescript
export const colors = {
  primary: '#FF6B9D', // Wellness pink
  secondary: '#4ECDC4', // Calming teal
  neutral: '#F8F9FA', // Clean background
};
```

**Development Tasks:**

- [ ] Initialize Expo project with TypeScript
- [ ] Set up Supabase project and configure RLS
- [ ] Create monorepo structure
- [ ] Configure EAS Build and GitHub Actions
- [ ] Establish basic design system

**Effort Estimate:** 5 story points

## Story 1.2: User Registration and Authentication

As a woman wanting to track my health,
I want to create a secure account with email/password or social login,
so that my personal health data is protected and accessible only to me.

**Acceptance Criteria:**

1. Email/password registration form with validation (email format, password strength)
2. Social login integration with Google and Apple Sign-In
3. Email verification flow for new registrations
4. Password reset functionality with email-based reset links
5. Secure authentication state management throughout the app
6. Proper error handling and user feedback for authentication failures
7. Redirect to welcome onboarding flow after successful first-time registration

**Implementation Details:**

**Components:**

- `AuthScreen.tsx` - Main auth interface
- `SignUpForm.tsx` - Registration form
- `SignInForm.tsx` - Login form
- `SocialLogin.tsx` - Google/Apple login buttons

**Auth Setup:**

```typescript
// Supabase auth configuration
const { data, error } = await supabase.auth.signUp({
  email: email,
  password: password,
  options: {
    emailRedirectTo: 'your-app://auth/callback',
  },
});
```

**State Management:**

```typescript
// useAuthStore with Zustand
interface AuthState {
  user: User | null;
  session: Session | null;
  isLoading: boolean;
  signIn: (email: string, password: string) => Promise<void>;
  signOut: () => Promise<void>;
}
```

**Social Login:**

- Google: `@react-native-google-signin/google-signin`
- Apple: `@invertase/react-native-apple-authentication`

**Development Tasks:**

- [ ] Create auth forms with validation
- [ ] Set up Supabase auth configuration
- [ ] Implement social login providers
- [ ] Add auth state management
- [ ] Build email verification flow

**Effort Estimate:** 6 story points

## Story 1.3: Basic User Profile Creation

As a registered user,
I want to create my basic profile with essential information,
so that the app can provide personalized health tracking experience.

**Acceptance Criteria:**

1. Simple profile creation form with name and age fields only
2. Form validation with clear error messages and user guidance
3. Profile data persistence to Supabase with proper user data isolation
4. Clean, welcoming interface following established design system
5. Profile data retrieval and display in user-friendly format
6. Seamless transition to main app navigation after profile completion

**Implementation Details:**

**Components:**

- `ProfileSetup.tsx` - Profile creation form
- `ProfileDisplay.tsx` - Profile view component

**Database Schema:**

```sql
user_profiles (
  id uuid PRIMARY KEY REFERENCES auth.users(id),
  name text NOT NULL,
  age integer CHECK (age >= 13 AND age <= 65),
  created_at timestamp DEFAULT NOW(),
  updated_at timestamp DEFAULT NOW()
);
```

**Form Validation:**

```typescript
const profileSchema = z.object({
  name: z.string().min(2, 'Name must be at least 2 characters'),
  age: z.number().min(13).max(65, 'Age must be between 13-65'),
});
```

**API Integration:**

```typescript
// Create profile
const { data, error } = await supabase
  .from('user_profiles')
  .insert({ name, age, id: user.id });
```

**Development Tasks:**

- [ ] Create profile form with validation
- [ ] Set up user_profiles table with RLS
- [ ] Implement profile creation API
- [ ] Add profile display component
- [ ] Handle form submission and navigation

**Effort Estimate:** 4 story points

## Story 1.4: Welcome Experience and Basic Navigation

As a new user,
I want to see a welcoming, stylish interface with clear navigation,
so that I feel confident and excited to start tracking my health.

**Acceptance Criteria:**

1. Welcome screen with calming, wellness-focused design aesthetic
2. Basic app navigation structure (tabs or drawer) with placeholder screens
3. Onboarding flow that introduces key app concepts briefly
4. Calendar component foundation setup for seamless Epic 2 integration
5. Consistent styling across all screens following design system
6. Smooth transitions and animations that feel polished and responsive
7. Health check functionality that confirms successful Supabase connection to users

**Implementation Details:**

**Components:**

- `WelcomeScreen.tsx` - Landing welcome page
- `OnboardingFlow.tsx` - 3-step intro slides
- `TabNavigation.tsx` - Bottom tab navigation
- `CalendarPlaceholder.tsx` - Basic calendar foundation

**Navigation Structure:**

```typescript
// React Navigation bottom tabs
const TabNavigator = () => (
  <Tab.Navigator>
    <Tab.Screen name="Calendar" component={CalendarScreen} />
    <Tab.Screen name="Insights" component={InsightsScreen} />
    <Tab.Screen name="Profile" component={ProfileScreen} />
  </Tab.Navigator>
);
```

**Onboarding Flow:**

- Slide 1: "Track your cycle effortlessly"
- Slide 2: "Understand your body patterns"
- Slide 3: "Take control of your health"

**Health Check:**

```typescript
// Supabase connection test
const healthCheck = async () => {
  const { data, error } = await supabase.from('user_profiles').select('count');
  return !error;
};
```

**Development Tasks:**

- [ ] Create welcome and onboarding screens
- [ ] Set up React Navigation with tabs
- [ ] Build basic calendar placeholder
- [ ] Add health check functionality
- [ ] Implement smooth screen transitions

**Effort Estimate:** 5 story points
