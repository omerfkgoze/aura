# Data Models

PRD'den alınan core business entities'leri analiz ederek frontend ve backend arasında paylaşılacak veri modellerini tanımlıyorum:

**Core Entities Identified:**

1. **User** - Profile ve authentication bilgileri
2. **Cycle** - Menstrual cycle ana verisi
3. **Period** - Period start/end dates
4. **Symptom** - Daily symptom tracking
5. **Mood** - Emotional pattern tracking
6. **Prediction** - Cycle ve ovulation predictions

## User Profile Model

**Purpose:** User kimlik bilgileri ve health preferences

**Key Attributes:**

- id: UUID - Unique user identifier
- email: string - Authentication email
- name: string - Display name
- dateOfBirth: Date - Age calculation for health insights
- avgCycleLength: number - Personal average for predictions
- createdAt: Date - Account creation timestamp
- updatedAt: Date - Last profile update

**TypeScript Interface:**

```typescript
interface User {
  id: string;
  email: string;
  name: string;
  dateOfBirth: Date;
  avgCycleLength?: number;
  createdAt: Date;
  updatedAt: Date;
}
```

**Relationships:**

- One User has many Cycles
- One User has many Symptoms
- One User has many Moods

## Cycle Model

**Purpose:** Menstrual cycle ana container ve cycle-level calculations

**Key Attributes:**

- id: UUID - Unique cycle identifier
- userId: UUID - Foreign key to User
- startDate: Date - Cycle start date (period start)
- endDate: Date - Cycle end date (next period start - 1)
- length: number - Calculated cycle length in days
- status: enum - 'active', 'completed', 'predicted'

**TypeScript Interface:**

```typescript
interface Cycle {
  id: string;
  userId: string;
  startDate: Date;
  endDate?: Date;
  length?: number;
  status: 'active' | 'completed' | 'predicted';
  createdAt: Date;
  updatedAt: Date;
}
```

**Relationships:**

- Many Cycles belong to one User
- One Cycle has one Period
- One Cycle has many Symptoms
- One Cycle has many Predictions

## Period Model

**Purpose:** Specific period dates within a cycle

**Key Attributes:**

- id: UUID - Unique period identifier
- cycleId: UUID - Foreign key to Cycle
- startDate: Date - Period start date
- endDate: Date - Period end date
- flow: enum - 'light', 'medium', 'heavy'
- notes: string - Optional user notes

**TypeScript Interface:**

```typescript
interface Period {
  id: string;
  cycleId: string;
  startDate: Date;
  endDate?: Date;
  flow?: 'light' | 'medium' | 'heavy';
  notes?: string;
  createdAt: Date;
  updatedAt: Date;
}
```

**Relationships:**

- Many Periods belong to one Cycle
