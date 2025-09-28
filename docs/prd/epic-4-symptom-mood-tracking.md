# Epic 4: Symptom & Mood Tracking

**Epic Goal:** Enable comprehensive daily symptom logging and mood tracking with pattern recognition integration. This epic expands tracking capabilities beyond periods to provide holistic cycle awareness.

## Story 4.1: Daily Symptom Logging

As a user,
I want to log daily symptoms related to my cycle,
so that I can identify patterns and better understand my body's signals.

**Acceptance Criteria:**

1. Quick symptom entry interface with common symptoms (cramps, bloating, headaches)
2. Severity scales (1-5 or mild/moderate/severe) for each symptom
3. Custom symptom addition capability for personalized tracking
4. Visual integration with calendar showing symptom intensity
5. Bulk entry option for multiple symptoms on same day
6. Historical symptom view and basic pattern identification
7. Data storage integrated with existing Supabase sync system

**Implementation Details:**

**Components Required:**

- `SymptomEntryModal.tsx` - Quick symptom logging interface
- `SymptomSelector.tsx` - Grid-based symptom selection
- `SeveritySlider.tsx` - 1-5 severity rating component
- `CustomSymptomCreator.tsx` - Add new symptom capability
- `SymptomCalendarOverlay.tsx` - Calendar integration for symptoms
- `SymptomHistoryView.tsx` - Historical symptom patterns

**Data Schema:**

```sql
symptoms (
  id uuid PRIMARY KEY,
  user_id uuid REFERENCES auth.users(id),
  date date NOT NULL,
  symptom_type varchar(50) NOT NULL,
  severity integer CHECK (severity >= 1 AND severity <= 5),
  custom_symptom varchar(100),
  notes text,
  created_at timestamp DEFAULT NOW()
);

-- Predefined symptom types
symptom_types (
  id uuid PRIMARY KEY,
  name varchar(50) UNIQUE NOT NULL,
  category varchar(30) NOT NULL, -- 'physical', 'emotional', 'custom'
  icon varchar(20), -- emoji or icon name
  color varchar(7) -- hex color for UI
);
```

**Symptom Categories:**

```typescript
const PREDEFINED_SYMPTOMS = {
  physical: [
    { name: 'Cramps', icon: '🩸', color: '#FF6B9D' },
    { name: 'Bloating', icon: '🎈', color: '#FFB366' },
    { name: 'Headache', icon: '🤕', color: '#FF9999' },
    { name: 'Breast Tenderness', icon: '💜', color: '#B19CD9' },
    { name: 'Fatigue', icon: '😴', color: '#87CEEB' },
    { name: 'Nausea', icon: '🤢', color: '#98FB98' },
  ],
  emotional: [
    { name: 'Mood Swings', icon: '🎭', color: '#DDA0DD' },
    { name: 'Irritability', icon: '😤', color: '#FA8072' },
    { name: 'Anxiety', icon: '😰', color: '#F0E68C' },
  ],
};
```

**UI/UX Design:**

- Grid layout for quick symptom selection
- Color-coded severity indicators
- Swipe gestures for quick severity adjustment
- Auto-complete for custom symptoms
- Visual symptom intensity on calendar dots

**Calendar Integration:**

```typescript
// Extend existing calendar day styling
interface CalendarDayProps {
  // ... existing props
  symptoms?: SymptomData[];
  showSymptomIndicators?: boolean;
}

// Visual indicators for symptoms on calendar
const renderSymptomIndicators = (symptoms: SymptomData[]) => {
  return symptoms
    .slice(0, 3)
    .map(symptom => (
      <SymptomDot
        key={symptom.id}
        color={symptom.color}
        severity={symptom.severity}
      />
    ));
};
```

**Pattern Recognition:**

- Symptom frequency analysis
- Cycle phase correlation
- Severity trend identification
- Common symptom combinations

**API Endpoints:**

- `POST /api/symptoms` - Log new symptom
- `GET /api/symptoms/:userId?date=:date` - Get symptoms for date
- `GET /api/symptoms/:userId/patterns` - Get symptom patterns
- `POST /api/symptoms/custom` - Add custom symptom type

**Development Tasks:**

- [ ] Create symptom data models and types
- [ ] Build quick entry UI with grid layout
- [ ] Implement severity rating component
- [ ] Add custom symptom creation flow
- [ ] Integrate symptom indicators with calendar
- [ ] Build symptom history and patterns view
- [ ] Add symptom sync with offline support
- [ ] Create comprehensive symptom testing

**Effort Estimate:** 7 story points

## Story 4.2: Mood and Emotional Tracking

As a user,
I want to track my mood changes throughout my cycle,
so that I can understand emotional patterns related to my hormonal changes.

**Acceptance Criteria:**

1. Simple mood selection interface with emoji or scale-based input
2. Multiple mood dimensions (energy, irritability, happiness, anxiety)
3. Quick daily mood check-in with minimal time investment
4. Mood trends visualization showing patterns across cycle phases
5. Correlation insights between mood and cycle timing
6. Privacy-focused mood data with user control over visibility
7. Integration with symptom data for comprehensive health picture

**Implementation Details:**

**Components Required:**

- `MoodCheckIn.tsx` - Daily mood entry interface
- `MoodDimensionSlider.tsx` - Multi-dimensional mood rating
- `MoodTrendsChart.tsx` - Mood visualization over time
- `MoodInsights.tsx` - Cycle correlation analysis
- `MoodPrivacySettings.tsx` - Privacy controls for mood data
- `MoodSymptomCorrelation.tsx` - Combined mood-symptom insights

**Data Schema:**

```sql
moods (
  id uuid PRIMARY KEY,
  user_id uuid REFERENCES auth.users(id),
  date date NOT NULL,
  overall_mood integer CHECK (overall_mood >= 1 AND overall_mood <= 5),
  energy_level integer CHECK (energy_level >= 1 AND energy_level <= 5),
  stress_level integer CHECK (stress_level >= 1 AND stress_level <= 5),
  happiness_level integer CHECK (happiness_level >= 1 AND happiness_level <= 5),
  anxiety_level integer CHECK (anxiety_level >= 1 AND anxiety_level <= 5),
  irritability_level integer CHECK (irritability_level >= 1 AND irritability <= 5),
  notes text,
  created_at timestamp DEFAULT NOW(),
  UNIQUE(user_id, date)
);
```

**Mood Dimensions:**

```typescript
interface MoodEntry {
  date: Date;
  overallMood: 1 | 2 | 3 | 4 | 5;
  dimensions: {
    energy: 1 | 2 | 3 | 4 | 5;
    stress: 1 | 2 | 3 | 4 | 5;
    happiness: 1 | 2 | 3 | 4 | 5;
    anxiety: 1 | 2 | 3 | 4 | 5;
    irritability: 1 | 2 | 3 | 4 | 5;
  };
  notes?: string;
}

const MOOD_EMOJIS = {
  1: '😢', // Very low
  2: '😕', // Low
  3: '😐', // Neutral
  4: '🙂', // Good
  5: '😄', // Great
};
```

**Quick Check-in Interface:**

- Swipeable emoji selector for overall mood
- Expandable detailed view for dimensions
- Smart defaults based on historical patterns
- One-tap entry for repeated patterns
- Gentle daily reminders with customizable timing

**Mood Trends Visualization:**

```typescript
// Chart.js integration for mood trends
const MoodTrendChart = ({ moodData, cyclePhases }) => {
  const chartData = {
    labels: moodData.map(entry => format(entry.date, 'MMM d')),
    datasets: [
      {
        label: 'Overall Mood',
        data: moodData.map(entry => entry.overallMood),
        borderColor: '#FF6B9D',
        backgroundColor: 'rgba(255, 107, 157, 0.1)',
      },
      {
        label: 'Energy Level',
        data: moodData.map(entry => entry.dimensions.energy),
        borderColor: '#4ECDC4',
        backgroundColor: 'rgba(78, 205, 196, 0.1)',
      },
    ],
  };

  // Add cycle phase annotations
  const annotations = cyclePhases.map(phase => ({
    type: 'box',
    xMin: phase.startDate,
    xMax: phase.endDate,
    backgroundColor: phase.color,
    label: { content: phase.name, enabled: true },
  }));
};
```

**Correlation Analysis:**

- Mood patterns vs cycle phases
- Pre-menstrual mood changes
- Ovulation mood correlations
- Seasonal mood adjustments
- Symptom-mood relationship mapping

**Privacy Controls:**

- Granular sharing permissions
- Export controls for healthcare providers
- Data retention preferences
- Anonymous analytics opt-in/out

**API Endpoints:**

- `POST /api/moods` - Log daily mood
- `GET /api/moods/:userId/trends` - Get mood trends
- `GET /api/moods/:userId/correlations` - Mood-cycle correlations
- `PUT /api/moods/:userId/privacy` - Update privacy settings

**Development Tasks:**

- [ ] Create mood data models and validation
- [ ] Build emoji-based mood entry interface
- [ ] Implement multi-dimensional mood sliders
- [ ] Add mood trends visualization with Chart.js
- [ ] Build cycle-mood correlation analysis
- [ ] Create privacy settings for mood data
- [ ] Integrate mood indicators with calendar
- [ ] Add comprehensive mood analytics testing

**Effort Estimate:** 8 story points
