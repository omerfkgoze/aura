# Coding Standards

AI agents için MİNİMAL ama KRİTİK standartlar. Yalnızca project-specific kurallara odaklanır, common mistake'leri önler.

## Critical Fullstack Rules

- **Type Sharing:** Always define types in packages/shared and import from there - _Rationale:_ Ensures type consistency between mobile and backend\_
- **API Calls:** Never make direct HTTP calls - use the service layer from services/ directory - _Rationale:_ Centralizes error handling and offline support\_
- **Environment Variables:** Access only through config objects, never process.env directly - _Rationale:_ Enables proper validation and type safety\_
- **Database Access:** All Supabase queries must use RLS-enabled tables with proper user context - _Rationale:_ Ensures health data privacy\_
- **Error Handling:** All async functions must use try/catch with proper error typing - _Rationale:_ Critical for health app reliability\_
- **State Updates:** Never mutate state directly - use proper Zustand patterns - _Rationale:_ Prevents UI inconsistencies in health tracking\_
- **JSDoc Documentation:** ALL public functions and interfaces MUST have comprehensive JSDoc comments - _Rationale:_ Essential for AI agent understanding and team collaboration\_

## JSDoc Documentation Requirements

**Mandatory for ALL:**

- Public functions and methods
- Public interfaces and types
- React components and custom hooks
- API service functions
- Utility functions
- Database schema definitions

**JSDoc Style Guide:**

````typescript
/**
 * Calculates the next predicted menstrual cycle start date based on historical data.
 * Uses a weighted average algorithm that prioritizes recent cycles.
 *
 * @param userId - The authenticated user's unique identifier
 * @param historicalCycles - Array of completed cycles, must contain at least 2 cycles
 * @param options - Configuration options for prediction algorithm
 * @param options.weightRecent - Whether to weight recent cycles more heavily (default: true)
 * @param options.maxCycles - Maximum number of cycles to consider (default: 12)
 * @returns Promise resolving to prediction result with confidence score
 *
 * @throws {ValidationError} When userId is invalid or historicalCycles is empty
 * @throws {InsufficientDataError} When less than 2 cycles provided
 *
 * @example
 * ```typescript
 * const prediction = await calculateNextCycle(
 *   'user-123',
 *   userCycles,
 *   { weightRecent: true, maxCycles: 6 }
 * );
 * console.log(`Next cycle: ${prediction.predictedDate}`);
 * ```
 *
 * @since 1.0.0
 * @see {@link CyclePrediction} for return type details
 * @see {@link validateCycleData} for data validation
 */
async function calculateNextCycle(
  userId: string,
  historicalCycles: Cycle[],
  options: PredictionOptions = {}
): Promise<CyclePrediction> {
  // Implementation...
}

/**
 * Represents a user's menstrual cycle data with tracking information.
 * Contains all necessary fields for cycle analysis and predictions.
 *
 * @interface Cycle
 * @since 1.0.0
 *
 * @example
 * ```typescript
 * const cycle: Cycle = {
 *   id: 'cycle-123',
 *   userId: 'user-456',
 *   startDate: new Date('2024-01-01'),
 *   endDate: new Date('2024-01-28'),
 *   length: 28,
 *   status: 'completed'
 * };
 * ```
 */
interface Cycle {
  /** Unique identifier for the cycle */
  id: string;
  /** Reference to the user who owns this cycle */
  userId: string;
  /** Date when the menstrual period started */
  startDate: Date;
  /** Date when the next cycle started (end of this cycle) */
  endDate?: Date;
  /** Calculated cycle length in days */
  length?: number;
  /** Current status of the cycle tracking */
  status: 'active' | 'completed' | 'predicted';
}

/**
 * React component for displaying and managing menstrual cycle calendar.
 * Provides interactive calendar interface with period tracking capabilities.
 *
 * @component
 * @param props - Component properties
 * @param props.userId - ID of the authenticated user
 * @param props.onDateSelect - Callback fired when user selects a date
 * @param props.initialDate - Initial date to display (defaults to today)
 * @param props.readOnly - Whether calendar is read-only (default: false)
 *
 * @returns JSX element rendering the cycle calendar
 *
 * @example
 * ```tsx
 * <CycleCalendar
 *   userId="user-123"
 *   onDateSelect={(date) => console.log('Selected:', date)}
 *   initialDate={new Date()}
 *   readOnly={false}
 * />
 * ```
 *
 * @since 1.0.0
 * @see {@link useCycleData} for data management hook
 */
const CycleCalendar: React.FC<CycleCalendarProps> = ({
  userId,
  onDateSelect,
  initialDate = new Date(),
  readOnly = false,
}) => {
  // Component implementation...
};
````

## Naming Conventions

| Element           | Frontend             | Backend              | Example                  |
| ----------------- | -------------------- | -------------------- | ------------------------ |
| Components        | PascalCase           | -                    | `CycleTracker.tsx`       |
| Hooks             | camelCase with 'use' | -                    | `useCycleData.ts`        |
| API Routes        | -                    | kebab-case           | `/api/cycle-predictions` |
| Database Tables   | -                    | snake_case           | `user_profiles`          |
| Edge Functions    | -                    | kebab-case           | `cycle-predictions.ts`   |
| Types/Interfaces  | PascalCase           | PascalCase           | `CyclePrediction`        |
| Service Functions | camelCase            | camelCase            | `calculateNextCycle`     |
| Constants         | SCREAMING_SNAKE_CASE | SCREAMING_SNAKE_CASE | `DEFAULT_CYCLE_LENGTH`   |

## File Organization Standards

```typescript
// File header example for all TypeScript files
/**
 * @fileoverview Cycle prediction algorithms and related utilities.
 * Contains core business logic for menstrual cycle forecasting.
 *
 * @version 1.0.0
 * @author Aura Development Team
 * @since 2024-01-01
 */

// Import organization (enforce with ESLint)
// 1. React/React Native imports
// 2. Third-party library imports
// 3. Internal shared package imports
// 4. Local relative imports

import React, { useState, useEffect } from 'react';
import { View, Text } from 'react-native';
import { supabase } from '@supabase/supabase-js';
import { format } from 'date-fns';

import { Cycle, CyclePrediction } from '@aura/shared/types';
import { validateCycleData } from '@aura/shared/utils';

import { useCycleData } from '../hooks/useCycleData';
import { CycleService } from '../services/CycleService';
```

## Error Handling Standards

````typescript
/**
 * Custom error class for cycle-related validation errors.
 * Extends base Error with additional context for health data validation.
 *
 * @class CycleValidationError
 * @extends Error
 *
 * @param message - Human-readable error message
 * @param field - The specific field that failed validation
 * @param value - The invalid value that caused the error
 *
 * @example
 * ```typescript
 * throw new CycleValidationError(
 *   'Cycle length must be between 21 and 35 days',
 *   'length',
 *   45
 * );
 * ```
 */
class CycleValidationError extends Error {
  constructor(
    message: string,
    public readonly field: string,
    public readonly value: unknown
  ) {
    super(message);
    this.name = 'CycleValidationError';
  }
}
````

## React Component Standards

````typescript
/**
 * Props interface for the CycleSummary component.
 * Defines all properties needed to display cycle summary information.
 *
 * @interface CycleSummaryProps
 * @since 1.0.0
 */
interface CycleSummaryProps {
  /** The cycle data to display */
  cycle: Cycle;
  /** Whether to show detailed statistics */
  showDetails?: boolean;
  /** Callback fired when user wants to edit the cycle */
  onEdit?: (cycleId: string) => void;
}

/**
 * Displays a summary card for a menstrual cycle with key statistics.
 * Shows cycle length, period duration, and status in a clean card layout.
 *
 * @component CycleSummary
 * @param props - Component properties
 * @returns JSX element rendering the cycle summary card
 *
 * @example
 * ```tsx
 * <CycleSummary
 *   cycle={userCycle}
 *   showDetails={true}
 *   onEdit={(id) => navigateToEdit(id)}
 * />
 * ```
 */
const CycleSummary: React.FC<CycleSummaryProps> = ({
  cycle,
  showDetails = false,
  onEdit
}) => {
  // Component implementation with proper JSDoc for internal functions too

  /**
   * Formats cycle length with appropriate unit and styling.
   * @param length - Cycle length in days
   * @returns Formatted string with proper pluralization
   */
  const formatCycleLength = (length: number): string => {
    return `${length} ${length === 1 ? 'day' : 'days'}`;
  };

  return (
    // JSX implementation
  );
};
````
