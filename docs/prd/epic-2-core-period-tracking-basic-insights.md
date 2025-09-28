# Epic 2: Core Period Tracking & Basic Insights

**Epic Goal:** Implement the core period tracking functionality that enables users to log their menstrual cycle data, view it on a calendar interface, and receive basic cycle calculations. This epic delivers the primary value proposition of Aura - simple, effective period tracking with immediate calculation feedback that helps users understand their cycle length and timing.

## Story 2.1: Period Logging Interface

As a user,
I want to log my period start and end dates through an intuitive interface,
so that I can easily track my menstrual cycle without complexity.

**Acceptance Criteria:**

1. Calendar-based period logging interface with date selection
2. Simple "Start Period" and "End Period" action buttons
3. Visual distinction for period days on calendar (color coding)
4. Edit capability for previously logged period dates
5. Form validation preventing illogical date entries (end before start)
6. Immediate visual feedback when period data is saved
7. Local storage with automatic Supabase sync when online

**Implementation Details:**

**Components Required:**

- `PeriodLoggingCalendar.tsx` - Main calendar interface with date selection
- `PeriodActionButtons.tsx` - Start/End period action buttons
- `PeriodDatePicker.tsx` - Date picker modal for editing
- `ValidationToast.tsx` - Error feedback component

**Data Flow:**

1. User selects date → `usePeriodStore` updates local state
2. Action button pressed → validation → local storage update
3. Background sync to Supabase when online
4. Calendar re-renders with updated period styling

**API Endpoints:**

- `POST /api/periods` - Create new period entry
- `PUT /api/periods/:id` - Update existing period entry
- `GET /api/periods?userId=:id` - Fetch user periods

**Database Schema:**

```sql
periods (
  id uuid PRIMARY KEY,
  user_id uuid REFERENCES auth.users(id),
  start_date date NOT NULL,
  end_date date,
  created_at timestamp DEFAULT NOW(),
  updated_at timestamp DEFAULT NOW()
);
```

**Validation Rules:**

- Start date cannot be in future
- End date must be after start date
- Maximum period length: 10 days
- No overlapping periods for same user

**Local Storage Schema:**

```typescript
interface PeriodData {
  id: string;
  startDate: Date;
  endDate?: Date;
  syncStatus: 'pending' | 'synced' | 'error';
}
```

**Development Tasks:**

- [ ] Create period data types in `packages/shared/types`
- [ ] Implement `usePeriodStore` Zustand store
- [ ] Build calendar component with React Native Elements
- [ ] Add period validation utilities
- [ ] Implement offline-first sync service
- [ ] Add comprehensive JSDoc documentation
- [ ] Write unit tests for validation logic
- [ ] Add E2E tests for period logging flow

**Effort Estimate:** 8 story points

## Story 2.2: Calendar Visualization and Navigation

As a user,
I want to view my period history on a clear, visual calendar,
so that I can easily see my cycle patterns at a glance.

**Acceptance Criteria:**

1. Monthly calendar view with clear period day indicators
2. Navigation between months with smooth transitions
3. Different visual states for period days, predicted days, and regular days
4. Today indicator to help users orient themselves in time
5. Touch interactions for date selection and period logging
6. Calendar data loads quickly from local storage with Supabase sync
7. Empty state messaging for new users with helpful guidance

**Implementation Details:**

**Components Required:**

- `CalendarView.tsx` - Main monthly calendar grid
- `CalendarNavigation.tsx` - Month/year navigation controls
- `CalendarDay.tsx` - Individual day cell component
- `CalendarLegend.tsx` - Visual legend for day types
- `EmptyCalendarState.tsx` - Onboarding guidance component

**Styling States:**

```typescript
type DayType =
  | 'period'
  | 'predicted'
  | 'fertile'
  | 'ovulation'
  | 'regular'
  | 'today';

const dayStyles = {
  period: { backgroundColor: '#FF6B9D', color: '#FFF' },
  predicted: { backgroundColor: '#FFB3D1', color: '#333' },
  fertile: { backgroundColor: '#A8E6CF', color: '#333' },
  ovulation: { backgroundColor: '#4ECDC4', color: '#FFF' },
  regular: { backgroundColor: 'transparent', color: '#333' },
  today: { borderColor: '#007AFF', borderWidth: 2 },
};
```

**Performance Optimizations:**

- Virtual scrolling for year views
- Memoized day components with React.memo
- Lazy loading of adjacent months
- Optimistic UI updates during navigation

**Animation Specifications:**

- Month transition: 300ms ease-in-out slide
- Day selection: 150ms scale + color change
- Loading skeleton: shimmer effect during data fetch

**Touch Interactions:**

- Single tap: Select date for period logging
- Long press: Show day details modal
- Swipe left/right: Navigate months
- Pinch: Switch between month/year view (future enhancement)

**Data Management:**

```typescript
interface CalendarData {
  periods: PeriodData[];
  predictions: PredictionData[];
  currentMonth: Date;
  isLoading: boolean;
  lastSync: Date;
}
```

**Development Tasks:**

- [ ] Create reusable calendar grid system
- [ ] Implement smooth month navigation
- [ ] Add day type styling system
- [ ] Build touch interaction handlers
- [ ] Implement data loading optimization
- [ ] Add accessibility labels and screen reader support
- [ ] Create empty state onboarding flow
- [ ] Write comprehensive component tests

**Effort Estimate:** 6 story points

## Story 2.3: Basic Cycle Calculation

As a user,
I want the app to automatically calculate my cycle length and next period prediction,
so that I can plan ahead and understand my natural rhythm.

**Acceptance Criteria:**

1. Automatic calculation of cycle length based on logged period data
2. Basic next period prediction using average cycle length
3. Prediction accuracy improves with more logged cycles (minimum 2 cycles for prediction)
4. Display of current cycle day and days until next predicted period
5. Simple statistics showing average cycle length and period duration
6. Graceful handling of irregular cycles with appropriate messaging
7. Basic calculation results like "Your cycle is typically X days" displayed prominently

**Implementation Details:**

**Components Required:**

- `CycleCalculator.tsx` - Main calculation engine component
- `CycleStatsCard.tsx` - Display cycle statistics
- `PredictionDisplay.tsx` - Next period prediction UI
- `CycleDayCounter.tsx` - Current cycle day indicator
- `IrregularCycleMessage.tsx` - Handling irregular patterns

**Core Algorithms:**

```typescript
/**
 * Calculates average cycle length from historical period data.
 * @param periods - Array of completed cycles
 * @returns Average cycle length in days
 */
function calculateAverageCycleLength(periods: Period[]): number {
  if (periods.length < 2) return 28; // Default assumption

  const cycleLengths = periods
    .slice(0, -1) // Exclude current incomplete cycle
    .map((period, index) => {
      const nextPeriod = periods[index + 1];
      return differenceInDays(nextPeriod.startDate, period.startDate);
    });

  return Math.round(cycleLengths.reduce((a, b) => a + b) / cycleLengths.length);
}

/**
 * Predicts next period start date based on cycle history.
 * @param lastPeriod - Most recent period data
 * @param averageCycleLength - Calculated average cycle length
 * @returns Predicted start date with confidence level
 */
function predictNextPeriod(
  lastPeriod: Period,
  averageCycleLength: number
): Prediction {
  const predictedDate = addDays(lastPeriod.startDate, averageCycleLength);
  const confidence = calculateConfidence(periods);

  return { predictedDate, confidence };
}
```

**Business Logic:**

- Minimum 2 complete cycles required for prediction
- Weight recent cycles more heavily (last 6 cycles)
- Flag irregular cycles (>7 days variation)
- Confidence scoring based on consistency

**Edge Cases Handling:**

- New users: Show default 28-day assumption
- Irregular cycles: Display range instead of single date
- Missing data: Graceful degradation with messaging
- Very long/short cycles: Validation and user education

**State Management:**

```typescript
interface CycleCalculationState {
  averageCycleLength: number;
  currentCycleDay: number;
  nextPredictedPeriod: Date | null;
  predictionConfidence: 'low' | 'medium' | 'high';
  isIrregular: boolean;
  lastCalculation: Date;
}
```

**API Endpoints:**

- `GET /api/cycle-calculations/:userId` - Get current calculations
- `POST /api/cycle-calculations/recalculate` - Trigger recalculation

**Development Tasks:**

- [ ] Implement cycle length calculation algorithms
- [ ] Build prediction confidence scoring
- [ ] Create cycle statistics UI components
- [ ] Add irregular cycle detection logic
- [ ] Implement real-time calculation updates
- [ ] Add comprehensive algorithm testing
- [ ] Build educational content for users
- [ ] Create calculation accuracy metrics

**Effort Estimate:** 5 story points

## Story 2.4: Data Synchronization and Offline Support

As a user,
I want my period data to be safely stored and synchronized across my devices,
so that I never lose my health tracking information.

**Acceptance Criteria:**

1. Real-time data sync to Supabase when internet connection is available
2. Offline mode allows logging period data without internet connection
3. Automatic sync of offline data when connection is restored
4. Conflict resolution for data changes made offline
5. Visual indicators showing sync status (synced, syncing, offline)
6. Data backup and recovery mechanisms to prevent data loss
7. User notification if sync fails with clear recovery options

**Implementation Details:**

**Components Required:**

- `SyncStatusIndicator.tsx` - Visual sync status display
- `OfflineManager.tsx` - Offline data management
- `ConflictResolver.tsx` - Data conflict resolution UI
- `SyncNotification.tsx` - Sync failure notifications
- `DataBackupService.tsx` - Backup and recovery service

**Sync Architecture:**

```typescript
interface SyncService {
  // Queue management for offline operations
  queueOperation(operation: SyncOperation): void;
  processQueue(): Promise<void>;

  // Conflict resolution
  resolveConflicts(conflicts: DataConflict[]): Promise<void>;

  // Status monitoring
  getSyncStatus(): SyncStatus;
  onStatusChange(callback: (status: SyncStatus) => void): void;
}

type SyncOperation = {
  id: string;
  type: 'create' | 'update' | 'delete';
  table: string;
  data: any;
  timestamp: Date;
  retryCount: number;
};
```

**Offline Storage Strategy:**

- Use AsyncStorage for React Native offline persistence
- Queue-based sync with retry mechanism
- Conflict detection based on timestamp comparison
- Pessimistic locking for critical health data

**Conflict Resolution Rules:**

1. **Server Wins:** For user profile changes
2. **Client Wins:** For period logging (user knows best)
3. **Merge Strategy:** For different field updates
4. **User Choice:** For complex conflicts with UI prompt

**Network Detection:**

```typescript
// Using @react-native-netinfo/netinfo
const useNetworkStatus = () => {
  const [isOnline, setIsOnline] = useState(true);
  const [syncStatus, setSyncStatus] = useState<SyncStatus>('synced');

  useEffect(() => {
    const unsubscribe = NetInfo.addEventListener(state => {
      setIsOnline(state.isConnected ?? false);
      if (state.isConnected) {
        // Trigger queue processing
        SyncService.processQueue();
      }
    });
    return unsubscribe;
  }, []);
};
```

**Error Handling:**

- Exponential backoff for failed sync operations
- Maximum retry limits to prevent infinite loops
- User-friendly error messages with recovery actions
- Critical health data prioritization in sync queue

**Data Integrity:**

- Checksum validation for synced data
- Atomic transactions for multi-table operations
- Rollback mechanisms for failed sync operations
- Regular data validation and cleanup

**API Design:**

- `GET /api/sync/status/:userId` - Get sync status
- `POST /api/sync/batch` - Batch sync operations
- `POST /api/sync/resolve-conflict` - Resolve data conflicts

**Development Tasks:**

- [ ] Implement offline queue management system
- [ ] Build network status monitoring
- [ ] Create conflict resolution algorithms
- [ ] Add sync status UI indicators
- [ ] Implement data backup mechanisms
- [ ] Build comprehensive sync testing
- [ ] Add sync performance monitoring
- [ ] Create user education for sync features

**Effort Estimate:** 8 story points
