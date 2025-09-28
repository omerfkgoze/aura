# Epic 5: Stylish Interface & Advanced Reporting

**Epic Goal:** Implement polished UI/UX design system and comprehensive reporting features. This epic delivers the final layer of polish and advanced insights that make Aura a premium health tracking experience.

## Story 5.1: Advanced UI Polish and Design System

As a user,
I want a beautiful, calming interface that makes health tracking feel welcoming,
so that I'm motivated to use the app consistently.

**Acceptance Criteria:**

1. Complete design system implementation with consistent styling
2. Smooth animations and micro-interactions throughout the app
3. Accessibility improvements (screen reader, contrast, touch targets)
4. Dark mode support with automatic system detection
5. Customizable color themes aligned with wellness aesthetics
6. Refined typography and spacing for optimal readability
7. Loading states and skeleton screens for perceived performance

**Implementation Details:**

**Components Required:**

- `DesignSystem.tsx` - Central design tokens and theme provider
- `AnimationLibrary.tsx` - Reusable animation components
- `AccessibilityWrapper.tsx` - Accessibility enhancement HOC
- `ThemeSelector.tsx` - Theme customization interface
- `SkeletonLoader.tsx` - Loading state components
- `Typography.tsx` - Consistent text components

**Design System Architecture:**

```typescript
// Design tokens structure
interface DesignTokens {
  colors: {
    primary: ColorPalette;
    secondary: ColorPalette;
    neutral: ColorPalette;
    semantic: SemanticColors;
  };
  typography: {
    fontFamily: FontFamily;
    fontSizes: FontScale;
    lineHeights: LineHeightScale;
    fontWeights: FontWeightScale;
  };
  spacing: SpacingScale;
  borderRadius: BorderRadiusScale;
  shadows: ShadowScale;
  animations: AnimationTokens;
}

// Theme variations
type ThemeVariant = 'light' | 'dark' | 'wellness' | 'minimal' | 'vibrant';

const themes: Record<ThemeVariant, DesignTokens> = {
  light: {
    /* light theme tokens */
  },
  dark: {
    /* dark theme tokens */
  },
  wellness: {
    /* calming wellness colors */
  },
  minimal: {
    /* minimal monochrome palette */
  },
  vibrant: {
    /* energetic color scheme */
  },
};
```

**Animation System:**

```typescript
// Predefined animations for consistency
const ANIMATIONS = {
  fadeIn: {
    from: { opacity: 0 },
    to: { opacity: 1 },
    duration: 300,
    easing: 'ease-out',
  },
  slideUp: {
    from: { transform: 'translateY(20px)', opacity: 0 },
    to: { transform: 'translateY(0)', opacity: 1 },
    duration: 400,
    easing: 'cubic-bezier(0.25, 0.46, 0.45, 0.94)',
  },
  scaleIn: {
    from: { transform: 'scale(0.9)', opacity: 0 },
    to: { transform: 'scale(1)', opacity: 1 },
    duration: 200,
    easing: 'ease-out',
  },
};

// Micro-interactions
const MICRO_INTERACTIONS = {
  buttonPress: 'scale(0.98)',
  cardHover: 'translateY(-2px)',
  iconSpin: 'rotate(360deg)',
  heartbeat: 'scale(1.1)',
};
```

**Accessibility Implementation:**

```typescript
// Accessibility enhancement HOC
const withAccessibility = <P extends object>(
  Component: React.ComponentType<P>
) => {
  return (props: P) => {
    const { announceForScreenReader } = useAccessibility();

    return (
      <AccessibilityInfo
        accessible={true}
        accessibilityRole="button"
        accessibilityLabel={props.accessibilityLabel}
        accessibilityHint={props.accessibilityHint}
      >
        <Component {...props} />
      </AccessibilityInfo>
    );
  };
};

// WCAG compliance checks
const ACCESSIBILITY_STANDARDS = {
  minTouchTarget: 44, // minimum 44x44pt touch targets
  contrastRatio: 4.5, // WCAG AA compliance
  fontSize: {
    minimum: 16,
    scaleFactor: 1.2, // for font scaling support
  },
};
```

**Dark Mode Implementation:**

```typescript
// System theme detection
const useSystemTheme = () => {
  const [isDarkMode, setIsDarkMode] = useState(
    Appearance.getColorScheme() === 'dark'
  );

  useEffect(() => {
    const subscription = Appearance.addChangeListener(({ colorScheme }) => {
      setIsDarkMode(colorScheme === 'dark');
    });
    return () => subscription?.remove();
  }, []);

  return isDarkMode;
};
```

**Skeleton Loading System:**

```typescript
// Adaptive skeleton components
const SkeletonCalendar = () => (
  <View style={styles.skeletonGrid}>
    {Array.from({ length: 35 }).map((_, index) => (
      <SkeletonBox key={index} width={40} height={40} />
    ))}
  </View>
);

const SkeletonCard = ({ lines = 3 }) => (
  <View style={styles.skeletonCard}>
    <SkeletonBox width="100%" height={20} />
    {Array.from({ length: lines }).map((_, i) => (
      <SkeletonBox key={i} width={`${90 - i * 10}%`} height={16} />
    ))}
  </View>
);
```

**Performance Optimizations:**

- Lazy loading for theme assets
- Memoized styled components
- Optimized re-renders with React.memo
- Efficient animation frame usage
- Image optimization and caching

**Development Tasks:**

- [ ] Create comprehensive design token system
- [ ] Implement theme provider and context
- [ ] Build animation library with Reanimated
- [ ] Add accessibility enhancements throughout
- [ ] Create dark mode implementation
- [ ] Build customizable theme selector
- [ ] Implement skeleton loading system
- [ ] Add performance monitoring for animations

**Effort Estimate:** 12 story points

## Story 5.2: Comprehensive Reporting and Data Export

As a user,
I want detailed reports and the ability to export my data,
so that I can share information with healthcare providers or keep personal records.

**Acceptance Criteria:**

1. Monthly and yearly cycle summary reports
2. Trend analysis charts for cycle length, symptoms, and mood patterns
3. PDF export functionality for healthcare provider sharing
4. CSV data export for personal record keeping
5. Customizable report date ranges and content selection
6. Privacy controls for what data is included in exports
7. Print-friendly report formatting with clear data visualization

**Implementation Details:**

**Components Required:**

- `ReportGenerator.tsx` - Main reporting engine
- `TrendAnalysisChart.tsx` - Advanced data visualization
- `PDFExporter.tsx` - PDF generation and formatting
- `CSVExporter.tsx` - Structured data export
- `ReportCustomizer.tsx` - Report configuration interface
- `PrintableReport.tsx` - Print-optimized layouts
- `DataPrivacyControls.tsx` - Export privacy management

**Report Types:**

```typescript
interface ReportConfiguration {
  type: 'monthly' | 'yearly' | 'custom' | 'healthcare';
  dateRange: {
    start: Date;
    end: Date;
  };
  includeData: {
    cycles: boolean;
    symptoms: boolean;
    moods: boolean;
    predictions: boolean;
    ovulation: boolean;
  };
  format: 'pdf' | 'csv' | 'json';
  privacyLevel: 'full' | 'summary' | 'anonymous';
}

// Healthcare provider report template
const HEALTHCARE_REPORT_TEMPLATE = {
  sections: [
    'Patient Summary',
    'Cycle Overview',
    'Symptom Patterns',
    'Mood Correlations',
    'Irregular Patterns',
    'Recommendations',
  ],
  charts: [
    'cycle-length-trends',
    'symptom-severity-heatmap',
    'mood-cycle-correlation',
  ],
};
```

**Advanced Data Visualization:**

```typescript
// Chart.js with custom healthcare visualizations
const TrendAnalysisCharts = {
  cycleLengthTrend: {
    type: 'line',
    data: cycleData,
    options: {
      scales: {
        y: { min: 20, max: 40, title: { text: 'Cycle Length (days)' } },
        x: { type: 'time', title: { text: 'Date' } },
      },
      plugins: {
        annotation: {
          annotations: normalRangeAnnotation, // 21-35 day normal range
        },
      },
    },
  },

  symptomHeatmap: {
    type: 'matrix',
    data: symptomMatrix,
    options: {
      scales: {
        x: { title: { text: 'Cycle Day' } },
        y: { title: { text: 'Symptom Type' } },
      },
      plugins: {
        tooltip: {
          callbacks: {
            title: context => `Day ${context.parsed.x}`,
            label: context => `${context.dataset.label}: ${context.parsed.v}/5`,
          },
        },
      },
    },
  },
};
```

**PDF Generation:**

```typescript
// React-PDF for healthcare-grade PDF reports
import {
  Document,
  Page,
  Text,
  View,
  StyleSheet,
  PDFDownloadLink,
} from '@react-pdf/renderer';

const HealthcareReport = ({ reportData }: { reportData: ReportData }) => (
  <Document>
    <Page size="A4" style={styles.page}>
      <View style={styles.header}>
        <Text style={styles.title}>Menstrual Health Report</Text>
        <Text style={styles.dateRange}>
          {format(reportData.dateRange.start, 'MMM d, yyyy')} -
          {format(reportData.dateRange.end, 'MMM d, yyyy')}
        </Text>
      </View>

      <View style={styles.summary}>
        <Text style={styles.sectionTitle}>Summary</Text>
        <Text>Average Cycle Length: {reportData.averageCycleLength} days</Text>
        <Text>Cycle Regularity: {reportData.regularity}</Text>
        <Text>Total Cycles Tracked: {reportData.totalCycles}</Text>
      </View>

      <View style={styles.charts}>
        <Text style={styles.sectionTitle}>Trend Analysis</Text>
        {/* Embedded chart images */}
      </View>
    </Page>
  </Document>
);
```

**CSV Export Structure:**

```typescript
// Structured CSV export for data portability
interface CSVExportRow {
  date: string;
  cycle_day: number;
  period_flow: 'none' | 'light' | 'medium' | 'heavy';
  symptoms: string; // comma-separated symptom list
  symptom_severity: string; // corresponding severity scores
  mood_overall: number;
  mood_energy: number;
  mood_stress: number;
  notes: string;
}

const generateCSV = (data: HealthData[]): string => {
  const headers = [
    'Date',
    'Cycle Day',
    'Period Flow',
    'Symptoms',
    'Symptom Severity',
    'Overall Mood',
    'Energy Level',
    'Stress Level',
    'Notes',
  ];

  const rows = data.map(entry => [
    format(entry.date, 'yyyy-MM-dd'),
    entry.cycleDay,
    entry.periodFlow,
    entry.symptoms.map(s => s.name).join(';'),
    entry.symptoms.map(s => s.severity).join(';'),
    entry.mood?.overall || '',
    entry.mood?.energy || '',
    entry.mood?.stress || '',
    entry.notes || '',
  ]);

  return [headers, ...rows]
    .map(row => row.map(cell => `"${cell}"`).join(','))
    .join('\n');
};
```

**Privacy Controls:**

```typescript
interface ExportPrivacySettings {
  includePersonalNotes: boolean;
  includeMoodDetails: boolean;
  includeSymptomDetails: boolean;
  anonymizeData: boolean;
  aggregateOnly: boolean;
  shareWithHealthcare: boolean;
}

// Data anonymization for research
const anonymizeData = (data: HealthData[]): AnonymizedData[] => {
  return data.map(entry => ({
    ...entry,
    userId: 'anonymous',
    personalNotes: undefined,
    detailedSymptoms: entry.includeSymptomDetails ? entry.symptoms : undefined,
  }));
};
```

**Edge Function for Report Generation:**

```typescript
// Supabase Edge Function: generate-report
export default async function generateReport(req: Request) {
  const { userId, reportConfig } = await req.json();

  const healthData = await fetchUserHealthData(userId, reportConfig.dateRange);
  const processedData = processDataForReport(healthData, reportConfig);

  switch (reportConfig.format) {
    case 'pdf':
      return generatePDFReport(processedData);
    case 'csv':
      return generateCSVReport(processedData);
    default:
      return new Response(JSON.stringify(processedData));
  }
}
```

**Development Tasks:**

- [ ] Create comprehensive report data processing
- [ ] Implement advanced chart visualizations
- [ ] Build PDF generation with React-PDF
- [ ] Add CSV export with proper formatting
- [ ] Create report customization interface
- [ ] Implement privacy controls for exports
- [ ] Add print-friendly report layouts
- [ ] Build Edge Function for server-side generation

**Effort Estimate:** 10 story points
