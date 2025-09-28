# API Specification

Tech Stack'ten seçilen **REST + Supabase SDK** yaklaşımına göre API specification'ı oluşturuyorum:

## Supabase Direct SDK Access

Primary olarak Supabase client SDK kullanarak direct database access:

```typescript
// Example: Get user's cycles with period data
const { data: cycles, error } = await supabase
  .from('cycles')
  .select(
    `
    *,
    periods(*),
    symptoms(count)
  `
  )
  .eq('user_id', userId)
  .order('start_date', { ascending: false });

// Example: Real-time subscription for cycle updates
const subscription = supabase
  .channel('cycles')
  .on(
    'postgres_changes',
    {
      event: '*',
      schema: 'public',
      table: 'cycles',
      filter: `user_id=eq.${userId}`,
    },
    payload => {
      console.log('Cycle updated:', payload);
    }
  )
  .subscribe();

// Example: Add new symptom with RLS
const { data, error } = await supabase.from('symptoms').insert({
  user_id: userId,
  cycle_id: currentCycleId,
  date: new Date().toISOString().split('T')[0],
  symptom_type: 'cramps',
  severity: 3,
  notes: 'Mild morning discomfort',
});
```

**Complete CRUD Operations for Each Entity:**

```typescript
// CYCLES - Complete CRUD
class CycleService {
  // Create new cycle
  static async createCycle(userId: string, startDate: Date) {
    return supabase
      .from('cycles')
      .insert({
        user_id: userId,
        start_date: startDate.toISOString().split('T')[0],
        status: 'active',
      })
      .select()
      .single();
  }

  // Get user cycles with pagination
  static async getUserCycles(userId: string, page = 0, limit = 10) {
    const from = page * limit;
    const to = from + limit - 1;

    return supabase
      .from('cycles')
      .select('*, periods(*)', { count: 'exact' })
      .eq('user_id', userId)
      .order('start_date', { ascending: false })
      .range(from, to);
  }

  // Update cycle (complete it)
  static async completeCycle(cycleId: string, endDate: Date) {
    const length = Math.floor(
      (endDate.getTime() - startDate.getTime()) / (1000 * 60 * 60 * 24)
    );

    return supabase
      .from('cycles')
      .update({
        end_date: endDate.toISOString().split('T')[0],
        length,
        status: 'completed',
        updated_at: new Date().toISOString(),
      })
      .eq('id', cycleId)
      .select();
  }

  // Delete cycle (soft delete by status)
  static async deleteCycle(cycleId: string) {
    return supabase
      .from('cycles')
      .update({ status: 'deleted' })
      .eq('id', cycleId);
  }
}

// PERIODS - Complete CRUD
class PeriodService {
  // Start new period
  static async startPeriod(cycleId: string, startDate: Date, flow?: string) {
    return supabase
      .from('periods')
      .insert({
        cycle_id: cycleId,
        start_date: startDate.toISOString().split('T')[0],
        flow: flow || 'medium',
      })
      .select()
      .single();
  }

  // End period
  static async endPeriod(periodId: string, endDate: Date) {
    return supabase
      .from('periods')
      .update({
        end_date: endDate.toISOString().split('T')[0],
        updated_at: new Date().toISOString(),
      })
      .eq('id', periodId)
      .select();
  }

  // Update period flow
  static async updatePeriodFlow(
    periodId: string,
    flow: 'light' | 'medium' | 'heavy'
  ) {
    return supabase
      .from('periods')
      .update({ flow, updated_at: new Date().toISOString() })
      .eq('id', periodId);
  }
}

// SYMPTOMS - Complete CRUD
class SymptomService {
  // Log daily symptoms
  static async logSymptoms(
    userId: string,
    date: Date,
    symptoms: Array<{ type: string; severity: number; notes?: string }>
  ) {
    const symptomsToInsert = symptoms.map(symptom => ({
      user_id: userId,
      date: date.toISOString().split('T')[0],
      symptom_type: symptom.type,
      severity: symptom.severity,
      notes: symptom.notes,
    }));

    return supabase.from('symptoms').insert(symptomsToInsert).select();
  }

  // Get symptoms for date range
  static async getSymptomsForRange(
    userId: string,
    startDate: Date,
    endDate: Date
  ) {
    return supabase
      .from('symptoms')
      .select('*')
      .eq('user_id', userId)
      .gte('date', startDate.toISOString().split('T')[0])
      .lte('date', endDate.toISOString().split('T')[0])
      .order('date', { ascending: true });
  }

  // Update symptom
  static async updateSymptom(
    symptomId: string,
    updates: Partial<{ severity: number; notes: string }>
  ) {
    return supabase
      .from('symptoms')
      .update(updates)
      .eq('id', symptomId)
      .select();
  }

  // Delete symptom
  static async deleteSymptom(symptomId: string) {
    return supabase.from('symptoms').delete().eq('id', symptomId);
  }
}
```

## Custom Edge Functions for Business Logic

Complex business logic için custom REST endpoints:

```yaml
openapi: 3.0.0
info:
  title: Aura Health Tracking API
  version: 1.0.0
  description: Custom business logic endpoints for Aura health tracking
servers:
  - url: https://your-project.supabase.co/functions/v1
    description: Supabase Edge Functions

paths:
  /cycle-predictions:
    post:
      summary: Generate cycle predictions
      description: Calculate next cycle predictions based on historical data
      security:
        - Bearer: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                userId:
                  type: string
                  format: uuid
                historicalCycles:
                  type: array
                  items:
                    $ref: '#/components/schemas/Cycle'
                predictionDays:
                  type: integer
                  default: 90
                  description: Number of days to predict ahead
      responses:
        '200':
          description: Successful prediction calculation
          content:
            application/json:
              schema:
                type: object
                properties:
                  nextCycleStart:
                    type: string
                    format: date
                  ovulationWindow:
                    type: object
                    properties:
                      start:
                        type: string
                        format: date
                      end:
                        type: string
                        format: date
                  confidence:
                    type: number
                    minimum: 0
                    maximum: 1
                  fertilityPredictions:
                    type: array
                    items:
                      type: object
                      properties:
                        date:
                          type: string
                          format: date
                        probability:
                          type: number
        '400':
          description: Invalid input data
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
        '401':
          description: Unauthorized
        '422':
          description: Insufficient data for prediction
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'

  /cycle-insights:
    get:
      summary: Get cycle insights and patterns
      description: Analyze historical data for patterns and insights
      security:
        - Bearer: []
      parameters:
        - name: userId
          in: query
          required: true
          schema:
            type: string
            format: uuid
        - name: months
          in: query
          schema:
            type: integer
            default: 6
            minimum: 1
            maximum: 24
        - name: includeSymptoms
          in: query
          schema:
            type: boolean
            default: true
      responses:
        '200':
          description: Cycle insights and patterns
          content:
            application/json:
              schema:
                type: object
                properties:
                  averageCycleLength:
                    type: number
                  cycleRegularity:
                    type: string
                    enum: [regular, irregular, unknown]
                  commonSymptoms:
                    type: array
                    items:
                      type: object
                      properties:
                        symptom:
                          type: string
                        frequency:
                          type: number
                        averageSeverity:
                          type: number
                  moodPatterns:
                    type: object
                    properties:
                      cyclicalMoods:
                        type: array
                        items:
                          type: object
                          properties:
                            phase:
                              type: string
                            commonMoods:
                              type: array
                              items:
                                type: string
                  periodPatterns:
                    type: object
                    properties:
                      averageDuration:
                        type: number
                      flowPatterns:
                        type: object
                  recommendations:
                    type: array
                    items:
                      type: object
                      properties:
                        type:
                          type: string
                        message:
                          type: string
                        priority:
                          type: string
                          enum: [low, medium, high]

  /export-data:
    post:
      summary: Export user health data
      description: Generate exportable health data in various formats
      security:
        - Bearer: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                userId:
                  type: string
                  format: uuid
                format:
                  type: string
                  enum: [json, csv, pdf]
                  default: json
                dateRange:
                  type: object
                  properties:
                    start:
                      type: string
                      format: date
                    end:
                      type: string
                      format: date
                includeData:
                  type: array
                  items:
                    type: string
                    enum: [cycles, periods, symptoms, moods, predictions]
                  default: [cycles, periods, symptoms]
      responses:
        '200':
          description: Data export successful
          content:
            application/json:
              schema:
                type: object
                properties:
                  downloadUrl:
                    type: string
                    format: uri
                  expiresAt:
                    type: string
                    format: date-time
                  format:
                    type: string
                  recordCount:
                    type: integer

  /health-check:
    get:
      summary: Health check endpoint
      description: Verify API and database connectivity
      responses:
        '200':
          description: Service healthy
          content:
            application/json:
              schema:
                type: object
                properties:
                  status:
                    type: string
                    enum: [healthy]
                  timestamp:
                    type: string
                    format: date-time
                  services:
                    type: object
                    properties:
                      database:
                        type: string
                        enum: [connected, disconnected]
                      auth:
                        type: string
                        enum: [active, inactive]

components:
  schemas:
    User:
      type: object
      required: [id, email, name]
      properties:
        id:
          type: string
          format: uuid
        email:
          type: string
          format: email
        name:
          type: string
          minLength: 1
          maxLength: 255
        dateOfBirth:
          type: string
          format: date
        avgCycleLength:
          type: number
          minimum: 21
          maximum: 35
          default: 28
        createdAt:
          type: string
          format: date-time
        updatedAt:
          type: string
          format: date-time

    Cycle:
      type: object
      required: [id, userId, startDate, status]
      properties:
        id:
          type: string
          format: uuid
        userId:
          type: string
          format: uuid
        startDate:
          type: string
          format: date
        endDate:
          type: string
          format: date
        length:
          type: number
          minimum: 21
          maximum: 45
        status:
          type: string
          enum: [active, completed, predicted]
        createdAt:
          type: string
          format: date-time
        updatedAt:
          type: string
          format: date-time

    Period:
      type: object
      required: [id, cycleId, startDate]
      properties:
        id:
          type: string
          format: uuid
        cycleId:
          type: string
          format: uuid
        startDate:
          type: string
          format: date
        endDate:
          type: string
          format: date
        flow:
          type: string
          enum: [light, medium, heavy]
          default: medium
        notes:
          type: string
          maxLength: 500
        createdAt:
          type: string
          format: date-time
        updatedAt:
          type: string
          format: date-time

    Symptom:
      type: object
      required: [id, userId, date, symptomType]
      properties:
        id:
          type: string
          format: uuid
        userId:
          type: string
          format: uuid
        cycleId:
          type: string
          format: uuid
        date:
          type: string
          format: date
        symptomType:
          type: string
          enum:
            [
              cramps,
              bloating,
              headache,
              nausea,
              fatigue,
              acne,
              breast_tenderness,
              mood_swings,
              other,
            ]
        severity:
          type: integer
          minimum: 1
          maximum: 5
        notes:
          type: string
          maxLength: 500
        createdAt:
          type: string
          format: date-time

    Mood:
      type: object
      required: [id, userId, date, moodType]
      properties:
        id:
          type: string
          format: uuid
        userId:
          type: string
          format: uuid
        cycleId:
          type: string
          format: uuid
        date:
          type: string
          format: date
        moodType:
          type: string
          enum:
            [
              happy,
              sad,
              anxious,
              irritable,
              calm,
              energetic,
              tired,
              emotional,
              other,
            ]
        intensity:
          type: integer
          minimum: 1
          maximum: 5
        notes:
          type: string
          maxLength: 500
        createdAt:
          type: string
          format: date-time

    Prediction:
      type: object
      required: [id, userId, predictionDate, predictionType, predictedDate]
      properties:
        id:
          type: string
          format: uuid
        userId:
          type: string
          format: uuid
        predictionDate:
          type: string
          format: date
        predictionType:
          type: string
          enum: [next_period, ovulation, cycle_end, fertility_window]
        predictedDate:
          type: string
          format: date
        confidence:
          type: number
          minimum: 0
          maximum: 1
        metadata:
          type: object
          description: Additional prediction context
        createdAt:
          type: string
          format: date-time

    Error:
      type: object
      required: [error, message]
      properties:
        error:
          type: string
          description: Error code
        message:
          type: string
          description: Human-readable error message
        details:
          type: object
          description: Additional error context
        timestamp:
          type: string
          format: date-time

  securitySchemes:
    Bearer:
      type: http
      scheme: bearer
      bearerFormat: JWT
      description: Supabase JWT token from authentication
```
