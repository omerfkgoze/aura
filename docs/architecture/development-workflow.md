# Development Workflow

Fullstack uygulama için development setup ve workflow:

## Local Development Setup

**Prerequisites:**

```bash
# Install Node.js 18+
node --version

# Install Expo CLI
npm install -g @expo/cli

# Install Supabase CLI
npm install -g supabase

# Install EAS CLI
npm install -g @expo/eas-cli

# Install Docker (required for Supabase local)
docker --version
```

**CRITICAL: Supabase Setup Sequence (Epic 1 Detailed Steps):**

```bash
# Step 1: Initialize Supabase Project
supabase login
supabase init

# Step 2: Start Local Supabase Services
# IMPORTANT: This must be done BEFORE any database operations
supabase start
# This starts: PostgreSQL, PostgREST, Realtime, Storage, Auth, Edge Functions
# Wait for "Started supabase local development setup" message

# Step 3: Verify Service Health
supabase status
# Expected services: ALL should show "healthy" status
# API URL: http://localhost:54321
# DB URL: postgresql://postgres:postgres@localhost:54322/postgres
# Studio URL: http://localhost:54323

# Step 4: Create and Apply Database Schema
# Generate initial migration
supabase db diff --file initial_schema
# Review the generated migration file in supabase/migrations/
# Apply migration
supabase db reset

# Step 5: Seed Development Data
supabase db seed

# Step 6: Generate TypeScript Types
supabase gen types typescript --local > packages/shared/src/types/database.ts

# Step 7: Test Edge Functions
supabase functions serve
# Test: curl -i --location --request POST 'http://localhost:54321/functions/v1/cycle-predictions'

# Step 8: Link to Production (Optional for local development)
# supabase link --project-ref <your-project-ref>
```

**TROUBLESHOOTING Common Supabase Issues:**

```bash
# Issue: Port conflicts
# Solution: Stop other services on ports 54321-54323
sudo lsof -i :54321
sudo kill -9 <PID>

# Issue: Docker permission errors
# Solution: Add user to docker group
sudo usermod -aG docker $USER
# Then restart terminal

# Issue: Database migration failures
# Solution: Reset and reapply
supabase db reset --linked=false
supabase migration repair <migration-version>

# Issue: Auth not working locally
# Solution: Check JWT secrets match
supabase status
# Verify SUPABASE_JWT_SECRET in .env.local matches
```

**Initial Setup:**

```bash
# Clone and install dependencies
git clone <repository>
cd aura
npm install

# FOLLOW SUPABASE SETUP SEQUENCE ABOVE EXACTLY
# Do not proceed until ALL Supabase services are "healthy"

# Setup environment variables
cp .env.example .env.local
# Edit with your LOCAL Supabase keys from 'supabase status'

# Link EAS project
eas init
```

**Third-Party Service Setup (Epic 1 Required Accounts):**

```bash
# CRITICAL: These accounts MUST be created BEFORE development starts

# 1. Supabase Account Setup
# Visit: https://supabase.com
# Create account with your primary email
# Create new project: "aura-health-tracker"
# Save project credentials:
echo "SUPABASE_URL=https://your-project.supabase.co" >> .env.local
echo "SUPABASE_ANON_KEY=your-anon-key" >> .env.local
echo "SUPABASE_SERVICE_ROLE_KEY=your-service-role-key" >> .env.local

# 2. Expo Account Setup
# Visit: https://expo.dev
# Create account (use same email as Supabase)
# Install EAS CLI: npm install -g @expo/eas-cli
# Login: eas login
# Create project: eas init --id com.yourname.aura

# 3. Apple Developer Account (iOS Distribution)
# Visit: https://developer.apple.com
# Enroll in Apple Developer Program ($99/year)
# Create App ID: com.yourname.aura
# Generate certificates via EAS: eas credentials

# 4. Google Play Console (Android Distribution)
# Visit: https://play.google.com/console
# Create developer account ($25 one-time fee)
# Create app: "Aura Health Tracker"
# Package name: com.yourname.aura
# Generate signing key via EAS: eas credentials

# 5. Push Notification Services (Auto-configured via Expo)
# Apple Push Notification service (APNs) - handled by EAS
# Firebase Cloud Messaging (FCM) - handled by EAS
# No manual setup required with Expo managed workflow

# 6. Development Tools Accounts
# GitHub account for repository
# Sentry account for error monitoring: https://sentry.io
# Create project: "aura-mobile"
echo "SENTRY_DSN=your-sentry-dsn" >> .env.local
```

**Account Verification Checklist:**

```bash
# Verify all accounts are properly set up

# Test Supabase connection
supabase projects list
# Should show your "aura-health-tracker" project

# Test Expo authentication
eas whoami
# Should show your username

# Test EAS credentials
eas credentials
# Should show iOS/Android certificates

# Test Sentry integration
# Add to app.json:
# "expo": {
#   "hooks": {
#     "postPublish": [
#       {
#         "file": "sentry-expo/upload-sourcemaps",
#         "config": {
#           "organization": "your-org",
#           "project": "aura-mobile"
#         }
#       }
#     ]
#   }
# }
```

**Development Commands:**

```bash
# Start all services
npm run dev

# Start mobile app only
npm run mobile:start

# Start Supabase services only
npm run supabase:start

# Run tests
npm run test          # All tests
npm run test:mobile   # Mobile tests only
npm run test:functions # Edge Function tests

# Database operations
npm run db:reset      # Reset local database
npm run db:migrate    # Apply migrations
npm run db:seed       # Seed test data

# Production builds
npm run build:ios     # iOS build via EAS
npm run build:android # Android build via EAS
npm run preview       # Preview build locally
```

## Environment Configuration

**Frontend (.env.local):**

```bash
EXPO_PUBLIC_SUPABASE_URL=http://localhost:54321
EXPO_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
EXPO_PUBLIC_APP_ENVIRONMENT=development
```

**Supabase (.env):**

```bash
SUPABASE_DB_PASSWORD=your-db-password
SUPABASE_JWT_SECRET=your-jwt-secret
SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
```
