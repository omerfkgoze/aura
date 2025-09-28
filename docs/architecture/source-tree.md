# Source Tree

Monorepo structure hem frontend hem backend'i accommodate eder:

```
aura/
├── .github/                    # CI/CD workflows
│   └── workflows/
│       ├── ci.yaml
│       └── deploy.yaml
├── apps/                       # Application packages
│   └── mobile/                 # React Native app
│       ├── src/
│       │   ├── components/     # UI components
│       │   ├── screens/        # Screen components
│       │   ├── hooks/          # Custom React hooks
│       │   ├── services/       # API client services
│       │   ├── stores/         # Zustand stores
│       │   ├── styles/         # Styled components
│       │   ├── utils/          # Utilities
│       │   └── types/          # Local types
│       ├── assets/             # Images, fonts
│       ├── __tests__/          # Mobile tests
│       ├── app.json            # Expo config
│       ├── eas.json            # EAS Build config
│       └── package.json
├── packages/                   # Shared packages
│   ├── shared/                 # Shared types/utilities
│   │   ├── src/
│   │   │   ├── types/          # TypeScript interfaces
│   │   │   ├── constants/      # Shared constants
│   │   │   ├── utils/          # Shared utilities
│   │   │   └── validations/    # Validation schemas
│   │   └── package.json
│   └── config/                 # Shared configuration
│       ├── eslint/
│       ├── typescript/
│       └── jest/
├── supabase/                   # Supabase configuration
│   ├── functions/              # Edge Functions
│   │   ├── cycle-predictions/
│   │   └── cycle-insights/
│   ├── migrations/             # Database migrations
│   ├── seed.sql                # Sample data
│   └── config.toml             # Supabase config
├── scripts/                    # Build/deploy scripts
├── docs/                       # Documentation
│   ├── prd/
│   ├── qa/
│   ├── stories/
│   └── architecture/
├── .env.example                # Environment template
├── package.json                # Root package.json
├── package-lock.json           # npm workspaces lock
└── README.md
```
