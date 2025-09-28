# Epic 3: Cycle Prediction & Visualization

**Epic Goal:** Add intelligent cycle prediction algorithms and ovulation window calculations with enhanced calendar visualization. This epic delivers advanced predictive capabilities that help users plan ahead and understand their fertility windows.

## Story 3.1: Ovulation Window Calculation

As a user,
I want to see my predicted ovulation days on the calendar,
so that I can understand my fertility window for family planning or awareness.

**Acceptance Criteria:**

1. Ovulation prediction based on cycle length and historical data
2. Visual indication of fertile window (typically 5-6 days) on calendar
3. Different styling for ovulation day vs fertile window days
4. Prediction accuracy improves with more cycle data
5. Educational content explaining ovulation timing and fertility
6. Graceful handling when insufficient data exists for prediction
7. Integration with existing calendar visualization system

**Implementation Details:**

**Components Required:**

- `OvulationCalculator.tsx` - Core ovulation prediction engine
- `FertileWindowDisplay.tsx` - Calendar integration for fertile days
- `OvulationEducation.tsx` - Educational content modal
- `FertilityInsights.tsx` - Prediction accuracy and insights

**Ovulation Algorithm:**

```typescript
/**
 * Calculates ovulation date using standard 14-day luteal phase.
 * @param cycleStartDate - First day of current cycle
 * @param averageCycleLength - User's average cycle length
 * @returns Predicted ovulation date and fertile window
 */
function calculateOvulation(
  cycleStartDate: Date,
  averageCycleLength: number
): FertileWindow {
  // Standard luteal phase is 14 days
  const ovulationDay = averageCycleLength - 14;
  const ovulationDate = addDays(cycleStartDate, ovulationDay);

  // Fertile window: 5 days before + ovulation day
  const fertileStart = subDays(ovulationDate, 5);
  const fertileEnd = ovulationDate;

  return {
    ovulationDate,
    fertileStart,
    fertileEnd,
    confidence: calculateOvulationConfidence(historicalData),
  };
}
```

**Calendar Integration:**

- Extend existing DayType enum with 'fertile' and 'ovulation'
- Update CalendarDay component styling
- Add fertile window legends and tooltips
- Implement ovulation day highlighting

**Data Schema Extensions:**

```sql
fertile_windows (
  id uuid PRIMARY KEY,
  user_id uuid REFERENCES auth.users(id),
  cycle_start_date date NOT NULL,
  ovulation_date date NOT NULL,
  fertile_start_date date NOT NULL,
  fertile_end_date date NOT NULL,
  confidence_score decimal(3,2),
  created_at timestamp DEFAULT NOW()
);
```

**Educational Content:**

- Ovulation science explanation
- Fertility window concept
- Prediction limitations and accuracy
- When to consult healthcare providers

**Development Tasks:**

- [ ] Implement ovulation calculation algorithms
- [ ] Extend calendar styling for fertile windows
- [ ] Create educational content components
- [ ] Add ovulation confidence scoring
- [ ] Integrate with existing calendar system
- [ ] Build fertility insights dashboard
- [ ] Add comprehensive fertility testing
- [ ] Create user onboarding for fertility tracking

**Effort Estimate:** 6 story points

## Story 3.2: Enhanced Prediction Algorithms

As a user,
I want more accurate cycle predictions based on my personal patterns,
so that I can rely on the app for planning important events.

**Acceptance Criteria:**

1. Improved prediction algorithm considering cycle length variations
2. Weight recent cycles more heavily than older data
3. Seasonal or pattern-based adjustments for irregular cycles
4. Confidence indicators for predictions (high/medium/low accuracy)
5. Multiple prediction scenarios for irregular cycle users
6. Machine learning foundation for future enhancement capability
7. Clear explanation of how predictions are calculated

**Implementation Details:**

**Components Required:**

- `AdvancedPredictionEngine.tsx` - ML-ready prediction algorithms
- `PredictionConfidence.tsx` - Confidence scoring and display
- `MultiScenarioDisplay.tsx` - Multiple prediction scenarios
- `AlgorithmExplainer.tsx` - User education about predictions

**Enhanced Algorithms:**

```typescript
/**
 * Advanced cycle prediction using weighted historical analysis.
 * @param historicalCycles - User's cycle history
 * @param options - Prediction configuration options
 * @returns Enhanced prediction with confidence metrics
 */
function enhancedCyclePrediction(
  historicalCycles: Cycle[],
  options: PredictionOptions
): EnhancedPrediction {
  // Weight recent cycles more heavily
  const weightedCycles = historicalCycles.map((cycle, index) => ({
    ...cycle,
    weight: Math.exp(-0.1 * index), // Exponential decay for older cycles
  }));

  // Calculate variance for confidence scoring
  const cycleLengths = weightedCycles.map(c => c.length);
  const variance = calculateVariance(cycleLengths);
  const confidence = mapVarianceToConfidence(variance);

  // Generate multiple scenarios for irregular cycles
  if (variance > IRREGULAR_THRESHOLD) {
    return generateMultipleScenarios(weightedCycles);
  }

  return generateSinglePrediction(weightedCycles, confidence);
}
```

**Machine Learning Foundation:**

- Feature engineering for cycle patterns
- Seasonal adjustment calculations
- Anomaly detection for unusual cycles
- Prediction accuracy tracking for model improvement

**Confidence Scoring System:**

```typescript
type ConfidenceLevel = 'high' | 'medium' | 'low';

function calculatePredictionConfidence(cycles: Cycle[]): ConfidenceLevel {
  const variance = calculateCycleLengthVariance(cycles);
  const dataPoints = cycles.length;

  if (variance < 2 && dataPoints >= 6) return 'high';
  if (variance < 5 && dataPoints >= 3) return 'medium';
  return 'low';
}
```

**Multi-Scenario Predictions:**

- Conservative estimate (longest recent cycles)
- Optimistic estimate (shortest recent cycles)
- Average estimate (weighted mean)
- Each with individual confidence scores

**Edge Function Implementation:**

```typescript
// Supabase Edge Function: enhanced-predictions
export default async function enhancedPredictions(req: Request) {
  const { userId } = await req.json();

  const cycles = await fetchUserCycles(userId);
  const predictions = enhancedCyclePrediction(cycles, {
    weightRecent: true,
    includeSeasonalAdjustment: true,
    generateMultipleScenarios: true,
  });

  return new Response(JSON.stringify(predictions));
}
```

**Data Analytics:**

- Track prediction accuracy over time
- User feedback on prediction usefulness
- Pattern recognition for cycle irregularities
- Algorithm performance metrics

**Development Tasks:**

- [ ] Implement weighted cycle analysis
- [ ] Build confidence scoring system
- [ ] Create multi-scenario prediction logic
- [ ] Add seasonal adjustment algorithms
- [ ] Build prediction accuracy tracking
- [ ] Create algorithm explanation UI
- [ ] Implement Edge Function for predictions
- [ ] Add comprehensive prediction testing

**Effort Estimate:** 10 story points
