# Design Document: Ingreva - Intelligent Ingredient Evaluator

## Overview

Ingreva is a personalized nutrition guidance platform that dynamically scores food items based on real-time nutritional needs. The system architecture consists of four primary layers:

1. **Input Layer**: Handles ingredient label scanning, OCR processing, and manual data entry
2. **Data Layer**: Manages user profiles, daily intake tracking, and food database
3. **Intelligence Layer**: Implements the dynamic scoring engine with AI-powered nutritional analysis
4. **Presentation Layer**: Delivers health insights and scores through mobile and web interfaces

The core innovation is the dynamic scoring algorithm that adjusts food recommendations based on what the user has already consumed during the current day, combined with their personal health goals. This creates a context-aware nutrition assistant rather than a static food database.

## Architecture

### System Components

```mermaid
graph TB
    subgraph "Client Layer"
        Mobile[Mobile App]
        Web[Web App]
    end
    
    subgraph "API Gateway"
        Gateway[API Gateway / Load Balancer]
    end
    
    subgraph "Application Layer"
        Auth[Authentication Service]
        Scan[Label Scanning Service]
        Score[Scoring Engine]
        Profile[Profile Service]
        Intake[Intake Tracking Service]
        Insight[Insight Generation Service]
    end
    
    subgraph "AI/ML Layer"
        OCR[OCR Engine]
        NLP[NLP Processor]
        Scoring[ML Scoring Model]
    end
    
    subgraph "Data Layer"
        UserDB[(User Database)]
        FoodDB[(Food Database)]
        IntakeDB[(Intake Database)]
        Cache[(Redis Cache)]
    end
    
    Mobile --> Gateway
    Web --> Gateway
    Gateway --> Auth
    Gateway --> Scan
    Gateway --> Score
    Gateway --> Profile
    Gateway --> Intake
    
    Scan --> OCR
    Scan --> NLP
    Scan --> FoodDB
    
    Score --> Scoring
    Score --> IntakeDB
    Score --> Profile
    Score --> Cache
    
    Profile --> UserDB
    Intake --> IntakeDB
    Intake --> Cache
    
    Score --> Insight
    Insight --> NLP
```

### Component Responsibilities

**Label Scanning Service**:
- Receives images of food labels from client applications
- Coordinates with OCR Engine to extract text
- Parses ingredient lists and nutrition facts
- Translates technical ingredient names using NLP Processor
- Stores or retrieves food data from Food Database

**Scoring Engine**:
- Calculates health scores (0-100) for food items
- Retrieves user's daily intake from cache or database
- Applies user's health goal parameters
- Considers nutrient balance and timing
- Returns scored results with reasoning

**Profile Service**:
- Manages user account data and health goals
- Stores body metrics and dietary preferences
- Handles profile updates and goal changes
- Provides user context to Scoring Engine

**Intake Tracking Service**:
- Records food items consumed throughout the day
- Maintains chronological intake log
- Implements daily reset at midnight (user timezone)
- Supports editing and deletion of intake entries
- Aggregates nutritional totals for the day

**Insight Generation Service**:
- Converts technical scoring data into plain language
- Generates explanations for high and low scores
- Highlights beneficial and concerning ingredients
- Provides actionable recommendations

## Components and Interfaces

### Label Scanning Service

**Interface: ScanLabel**
```
Input:
  - image: Binary (JPEG/PNG)
  - userId: String
  
Output:
  - foodItem: FoodItem
  - confidence: Float (0.0-1.0)
  - parsedIngredients: List<Ingredient>
  - nutritionFacts: NutritionFacts
```

**Interface: ParseIngredients**
```
Input:
  - rawText: String
  
Output:
  - ingredients: List<Ingredient>
  - warnings: List<String>
```

**Ingredient Translation Logic**:
- Maintains a mapping of technical names to plain language
- Uses NLP to identify chemical compounds and additives
- Provides health context for each ingredient
- Example: "Ascorbic acid" → "Vitamin C (antioxidant)"

### Scoring Engine

**Interface: CalculateScore**
```
Input:
  - foodItem: FoodItem
  - userId: String
  - timestamp: DateTime
  
Output:
  - healthScore: Integer (0-100)
  - reasoning: ScoringReasoning
  - recommendations: List<String>
```

**Interface: GetDailyIntake**
```
Input:
  - userId: String
  - date: Date
  
Output:
  - intakeLog: List<IntakeEntry>
  - aggregatedNutrients: NutrientTotals
```

**Scoring Algorithm**:

The scoring algorithm operates in multiple phases:

1. **Baseline Score Calculation**:
   - Start with a base score of 50
   - Adjust based on food's inherent nutritional quality
   - Consider ingredient quality and processing level

2. **Goal Alignment Adjustment**:
   - For weight loss goals: penalize high-calorie, high-fat foods
   - For weight gain goals: reward calorie-dense, nutrient-rich foods
   - For muscle building: reward high-protein foods
   - For maintenance: balance all macronutrients

3. **Daily Context Adjustment**:
   - Calculate nutrient ratios consumed so far today
   - Identify nutrient surpluses (consumed > target)
   - Identify nutrient deficits (consumed < target)
   - Increase score if food addresses deficits
   - Decrease score if food adds to surpluses

4. **Balance Bonus**:
   - Reward foods that improve overall daily balance
   - Penalize foods that create extreme imbalances
   - Apply smaller penalties for minor excesses

5. **Final Score Normalization**:
   - Ensure score stays within 0-100 range
   - Apply smoothing to avoid extreme swings
   - Round to nearest integer

**Scoring Formula (Pseudocode)**:
```
function calculateHealthScore(foodItem, userProfile, dailyIntake):
    baseScore = 50
    
    // Phase 1: Inherent quality
    qualityScore = assessFoodQuality(foodItem)
    baseScore += qualityScore
    
    // Phase 2: Goal alignment
    goalMultiplier = calculateGoalAlignment(foodItem, userProfile.healthGoal)
    baseScore *= goalMultiplier
    
    // Phase 3: Daily context
    nutrientTargets = calculateDailyTargets(userProfile)
    currentNutrients = aggregateNutrients(dailyIntake)
    
    for each nutrient in foodItem.nutrients:
        deficit = nutrientTargets[nutrient] - currentNutrients[nutrient]
        
        if deficit > 0:
            // User needs this nutrient
            adjustment = (foodItem.nutrients[nutrient] / deficit) * 10
            baseScore += min(adjustment, 15)
        else:
            // User has enough or too much
            surplus = abs(deficit)
            adjustment = (foodItem.nutrients[nutrient] / nutrientTargets[nutrient]) * 10
            baseScore -= min(adjustment, 20)
    
    // Phase 4: Balance bonus
    balanceScore = calculateBalanceImpact(foodItem, dailyIntake, nutrientTargets)
    baseScore += balanceScore
    
    // Phase 5: Normalize
    finalScore = clamp(baseScore, 0, 100)
    return round(finalScore)
```

### Profile Service

**Interface: CreateProfile**
```
Input:
  - userId: String
  - healthGoal: Enum (WEIGHT_LOSS, WEIGHT_GAIN, MUSCLE_BUILDING, MAINTENANCE)
  - bodyMetrics: BodyMetrics
  - dietaryPreferences: DietaryPreferences
  
Output:
  - profile: UserProfile
  - success: Boolean
```

**Interface: UpdateHealthGoal**
```
Input:
  - userId: String
  - newGoal: Enum
  
Output:
  - updatedProfile: UserProfile
  - success: Boolean
```

**Nutrient Target Calculation**:
- Based on user's health goal, calculate daily targets for:
  - Calories
  - Protein (grams)
  - Carbohydrates (grams)
  - Fats (grams)
  - Fiber (grams)
  - Sugar (grams)
  - Sodium (mg)
- Targets adjust based on body metrics (weight, height, age, activity level)

### Intake Tracking Service

**Interface: LogFood**
```
Input:
  - userId: String
  - foodItem: FoodItem
  - servingSize: Float
  - timestamp: DateTime
  
Output:
  - intakeEntry: IntakeEntry
  - updatedDailyTotals: NutrientTotals
```

**Interface: RemoveFood**
```
Input:
  - userId: String
  - entryId: String
  
Output:
  - success: Boolean
  - updatedDailyTotals: NutrientTotals
```

**Interface: ResetDailyIntake**
```
Input:
  - userId: String
  
Output:
  - success: Boolean
```

**Daily Reset Mechanism**:
- Scheduled job runs every minute
- Checks for users whose local midnight has passed
- Archives previous day's intake to historical storage
- Clears current day's intake cache
- Maintains 90 days of historical data for trends

### Insight Generation Service

**Interface: GenerateInsight**
```
Input:
  - healthScore: Integer
  - foodItem: FoodItem
  - scoringReasoning: ScoringReasoning
  - userProfile: UserProfile
  
Output:
  - insight: HealthInsight
```

**Insight Generation Logic**:
- Analyzes scoring reasoning to identify key factors
- Generates plain language explanations
- Highlights specific ingredients of concern or benefit
- Provides actionable next steps
- Adapts language based on score range:
  - 0-30: Strong discouragement with alternatives
  - 31-60: Moderate guidance with caveats
  - 61-85: Positive reinforcement with minor notes
  - 86-100: Strong encouragement

## Data Models

### FoodItem
```
{
  id: String,
  name: String,
  brand: String,
  servingSize: Float,
  servingUnit: String,
  ingredients: List<Ingredient>,
  nutritionFacts: NutritionFacts,
  createdAt: DateTime,
  source: Enum (SCANNED, MANUAL, DATABASE)
}
```

### Ingredient
```
{
  name: String,
  technicalName: String,
  plainLanguageName: String,
  category: Enum (PRESERVATIVE, SWEETENER, COLORANT, NUTRIENT, etc.),
  healthContext: String
}
```

### NutritionFacts
```
{
  calories: Float,
  protein: Float,
  carbohydrates: Float,
  fats: Float,
  saturatedFat: Float,
  transFat: Float,
  fiber: Float,
  sugar: Float,
  sodium: Float,
  vitamins: Map<String, Float>,
  minerals: Map<String, Float>
}
```

### UserProfile
```
{
  userId: String,
  healthGoal: Enum (WEIGHT_LOSS, WEIGHT_GAIN, MUSCLE_BUILDING, MAINTENANCE),
  bodyMetrics: {
    weight: Float,
    height: Float,
    age: Integer,
    gender: Enum,
    activityLevel: Enum
  },
  dietaryPreferences: {
    restrictions: List<String>,
    allergies: List<String>,
    preferences: List<String>
  },
  nutrientTargets: NutrientTargets,
  createdAt: DateTime,
  updatedAt: DateTime
}
```

### IntakeEntry
```
{
  id: String,
  userId: String,
  foodItem: FoodItem,
  servingSize: Float,
  timestamp: DateTime,
  nutrients: NutritionFacts,
  healthScore: Integer
}
```

### NutrientTargets
```
{
  dailyCalories: Float,
  dailyProtein: Float,
  dailyCarbs: Float,
  dailyFats: Float,
  dailyFiber: Float,
  dailySugarMax: Float,
  dailySodiumMax: Float
}
```

### ScoringReasoning
```
{
  baseScore: Float,
  goalAdjustment: Float,
  contextAdjustments: Map<String, Float>,
  balanceBonus: Float,
  finalScore: Integer,
  keyFactors: List<String>
}
```

### HealthInsight
```
{
  score: Integer,
  summary: String,
  explanation: String,
  beneficialIngredients: List<String>,
  concerningIngredients: List<String>,
  recommendations: List<String>,
  alternativeSuggestions: List<String>
}
```


## Correctness Properties

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Property 1: Label Parsing Completeness

*For any* valid food label image, the system should extract all ingredient names and nutritional information, and all required fields (serving size, calories, macronutrients, micronutrients) should be present in the parsed output.

**Validates: Requirements 1.1, 1.3**

### Property 2: Ingredient Translation Universality

*For any* technical or chemical ingredient name, the system should provide a plain language translation, and the translation should be non-empty and different from the technical name.

**Validates: Requirements 1.2**

### Property 3: Label Data Round-Trip

*For any* food item that is parsed and stored, retrieving it from storage should return equivalent ingredient and nutritional data.

**Validates: Requirements 1.5**

### Property 4: Parse Error Handling

*For any* invalid or corrupted label image, the system should return an error response prompting for manual input or clearer image, rather than producing incorrect parse results.

**Validates: Requirements 1.4**

### Property 5: Score Range Invariant

*For any* food item, user profile, and daily intake, the calculated health score must be an integer between 0 and 100 inclusive.

**Validates: Requirements 2.1**

### Property 6: Dynamic Scoring Based on Intake

*For any* food item and user profile, scoring the same food with different daily intake contexts should produce different health scores when the intake differences are nutritionally significant.

**Validates: Requirements 2.2, 2.5**

### Property 7: Nutrient Surplus Penalty

*For any* nutrient, if a user's daily intake already exceeds their target for that nutrient, then foods high in that nutrient should receive lower scores compared to when the user has not exceeded the target.

**Validates: Requirements 2.3**

### Property 8: Nutrient Deficit Reward

*For any* nutrient, if a user's daily intake is below their target for that nutrient, then foods containing that nutrient should receive higher scores compared to when the user has met the target.

**Validates: Requirements 2.4**

### Property 9: Temporal Isolation of Daily Intake

*For any* user, when calculating health scores, only food items consumed within the current calendar day should affect the score, and food from previous days should not influence current day scoring.

**Validates: Requirements 3.2**

### Property 10: Historical Data Preservation

*For any* user's daily intake from previous days, the historical data should remain accessible for viewing while not affecting current day score calculations.

**Validates: Requirements 3.3**

### Property 11: Chronological Intake Display

*For any* user's daily intake, when displayed, all food items should be ordered by timestamp in ascending chronological order.

**Validates: Requirements 7.3, 3.4**

### Property 12: Profile Creation Completeness

*For any* new user profile, all required fields (health goal, body metrics, dietary preferences) should be captured and stored.

**Validates: Requirements 4.1**

### Property 13: Goal-Based Score Differentiation

*For any* food item, when scored for two users with different health goals but otherwise identical profiles and daily intake, the health scores should differ in a direction consistent with each goal's nutritional priorities.

**Validates: Requirements 4.3, 5.1**

### Property 14: High-Calorie Food Scoring by Goal

*For any* food item that is high in calories and fats, the health score should be higher for users with weight gain goals compared to users with weight loss goals, assuming equivalent daily intake contexts.

**Validates: Requirements 5.2, 5.3**

### Property 15: High-Protein Food Scoring for Muscle Building

*For any* food item that is high in protein, the health score should be higher for users with muscle building goals compared to users with other goals, assuming equivalent daily intake contexts.

**Validates: Requirements 5.4**

### Property 16: Profile Update Immediate Effect

*For any* user profile update (especially health goal changes), health scores calculated after the update should reflect the new profile parameters, and should differ from scores calculated before the update for the same food items.

**Validates: Requirements 4.4**

### Property 17: Health Goal Modification Availability

*For any* user at any time, updating their health goal should succeed without restrictions based on time of day or current intake state.

**Validates: Requirements 4.5**

### Property 18: Score Explanation Presence

*For any* health score displayed to a user, the system should provide a non-empty plain language explanation of the score.

**Validates: Requirements 6.1**

### Property 19: Ingredient Impact Highlighting

*For any* food item with a health score, the system should identify and highlight at least one ingredient that positively or negatively impacts the user's health goal.

**Validates: Requirements 6.2**

### Property 20: Low Score Causal Explanation

*For any* food item with a health score below 40, the explanation should reference specific nutrients or ingredients that caused the low score.

**Validates: Requirements 6.3**

### Property 21: High Score Contextual Explanation

*For any* food item with a health score above 75, the explanation should include contextual reasoning about why it's a good choice at that moment (not just inherent food quality).

**Validates: Requirements 6.4**

### Property 22: Intake Logging Increases List

*For any* user's daily intake, logging a new food item should increase the intake list length by exactly one.

**Validates: Requirements 7.1**

### Property 23: Intake Entry Completeness

*For any* food item added to daily intake, the intake entry should contain timestamp, nutritional content, and serving size.

**Validates: Requirements 7.2**

### Property 24: Intake Modification Triggers Recalculation

*For any* food item in daily intake, when it is removed or its serving size is edited, subsequent health score calculations should reflect the updated intake state.

**Validates: Requirements 7.4, 7.5, 10.1**

### Property 25: Proportional Guidance Scaling

*For any* two food items with different health scores, the guidance provided should reflect the score difference, with higher scores receiving more positive guidance.

**Validates: Requirements 8.4**

### Property 26: Balance Restoration Reward

*For any* user with imbalanced nutrient intake (e.g., too much sugar, too little fiber), foods that help restore balance should receive higher scores compared to foods that worsen the imbalance.

**Validates: Requirements 9.1**

### Property 27: Balanced Intake Stability

*For any* user who has maintained good nutritional balance throughout the day, health scores for reasonable food choices should remain relatively stable and not show extreme variations.

**Validates: Requirements 9.2**

### Property 28: Indulgence Tolerance with Balance

*For any* user with overall good daily nutritional balance, a single indulgent food item should not receive an extremely low score (below 20) unless it creates severe imbalance.

**Validates: Requirements 9.3**

### Property 29: Goal-Specific Macronutrient Ratios

*For any* two users with different health goals, their calculated daily nutrient targets should reflect different macronutrient ratios appropriate for each goal.

**Validates: Requirements 9.5**

### Property 30: Current Data Usage in Scoring

*For any* health score calculation, the score should reflect the most recent daily intake data, including any food items logged within the last few seconds.

**Validates: Requirements 10.2**

### Property 31: Chronological Processing Order

*For any* sequence of food items logged in quick succession, the intake entries should maintain chronological order based on their timestamps.

**Validates: Requirements 10.4**

### Property 32: Score Consistency Across Queries

*For any* food item and user state, multiple score requests made within a short time window (without intake changes) should return identical health scores.

**Validates: Requirements 10.5**

### Property 33: Data Export Round-Trip

*For any* user's profile and intake data, exporting the data and then importing it should result in equivalent data being restored.

**Validates: Requirements 11.4**

### Property 34: Cross-Platform Data Consistency

*For any* user logged in on multiple devices, after synchronization, the daily intake and profile data should be identical across all devices.

**Validates: Requirements 12.3, 12.4**

### Property 35: Offline Logging with Sync

*For any* food items logged while offline, after network reconnection and synchronization, those items should appear in the daily intake with their original timestamps preserved.

**Validates: Requirements 12.5**

## Error Handling

### Label Scanning Errors

**Invalid Image Format**:
- Return error code: `INVALID_IMAGE_FORMAT`
- Message: "Unable to read image. Please ensure the image is in JPEG or PNG format."
- Action: Prompt user to upload a different image

**OCR Confidence Too Low**:
- Return error code: `LOW_CONFIDENCE_PARSE`
- Message: "Unable to clearly read the label. Please try a clearer photo with better lighting."
- Action: Allow manual ingredient entry as fallback

**Missing Nutrition Facts**:
- Return error code: `INCOMPLETE_LABEL`
- Message: "Nutrition facts panel not found. Please capture the full nutrition label."
- Action: Guide user to photograph the correct part of the package

### Scoring Errors

**Missing User Profile**:
- Return error code: `PROFILE_NOT_FOUND`
- Message: "Please complete your profile setup to receive personalized scores."
- Action: Redirect to profile creation flow

**Invalid Food Data**:
- Return error code: `INVALID_FOOD_DATA`
- Message: "Unable to score this food due to incomplete nutritional information."
- Action: Allow manual entry of missing nutrition facts

**Calculation Timeout**:
- Return error code: `SCORING_TIMEOUT`
- Message: "Score calculation is taking longer than expected. Please try again."
- Action: Retry with exponential backoff

### Data Synchronization Errors

**Sync Conflict**:
- Return error code: `SYNC_CONFLICT`
- Message: "Your data has been updated on another device. Refreshing..."
- Action: Use server data as source of truth, refresh client

**Network Unavailable**:
- Return error code: `NETWORK_UNAVAILABLE`
- Message: "No internet connection. Your data will sync when connection is restored."
- Action: Queue changes for later sync, allow offline operation

**Sync Failure**:
- Return error code: `SYNC_FAILED`
- Message: "Unable to sync your data. Retrying..."
- Action: Retry with exponential backoff, preserve local changes

### Profile Errors

**Invalid Health Goal**:
- Return error code: `INVALID_HEALTH_GOAL`
- Message: "Please select a valid health goal."
- Action: Display list of valid goals

**Incomplete Body Metrics**:
- Return error code: `INCOMPLETE_METRICS`
- Message: "Please provide your weight, height, age, and activity level for accurate recommendations."
- Action: Highlight missing fields

**Invalid Metric Values**:
- Return error code: `INVALID_METRIC_VALUE`
- Message: "Please enter a valid value for [field name]."
- Action: Show acceptable ranges for each metric

## Testing Strategy

### Dual Testing Approach

Ingreva requires both unit testing and property-based testing to ensure comprehensive correctness:

**Unit Tests** focus on:
- Specific examples of ingredient parsing (e.g., "ascorbic acid" → "Vitamin C")
- Edge cases like empty labels, zero-calorie foods, extreme serving sizes
- Integration points between services (API contracts, data transformations)
- Error conditions and error message formatting
- Specific scoring scenarios (e.g., "user ate 50g sugar, scores candy at 15")

**Property-Based Tests** focus on:
- Universal properties that hold for all inputs (all 35 properties listed above)
- Comprehensive input coverage through randomization
- Invariants that must never be violated (score range, data consistency)
- Metamorphic properties (nutrient surplus/deficit effects)
- Round-trip properties (parse/store/retrieve, export/import)

### Property-Based Testing Configuration

**Testing Library**: Use `fast-check` for JavaScript/TypeScript or `Hypothesis` for Python

**Test Configuration**:
- Minimum 100 iterations per property test
- Each test must reference its design document property
- Tag format: `Feature: ingreva, Property {number}: {property_text}`

**Example Property Test Structure**:
```typescript
// Feature: ingreva, Property 5: Score Range Invariant
test('health scores are always between 0 and 100', () => {
  fc.assert(
    fc.property(
      arbitraryFoodItem(),
      arbitraryUserProfile(),
      arbitraryDailyIntake(),
      (foodItem, userProfile, dailyIntake) => {
        const score = scoringEngine.calculateScore(foodItem, userProfile, dailyIntake);
        return score >= 0 && score <= 100;
      }
    ),
    { numRuns: 100 }
  );
});
```

### Test Data Generators

Property-based tests require generators for:
- **FoodItem**: Random nutrition facts, ingredient lists, serving sizes
- **UserProfile**: Random health goals, body metrics, dietary preferences
- **DailyIntake**: Random sequences of food items with timestamps
- **NutrientTargets**: Goal-appropriate daily targets
- **Images**: Valid and invalid label images for OCR testing

### Integration Testing

**API Integration Tests**:
- Test complete flows: scan → parse → score → display
- Test multi-device synchronization scenarios
- Test offline-to-online transitions
- Test daily reset at midnight across timezones

**Database Integration Tests**:
- Test data persistence and retrieval
- Test concurrent access patterns
- Test historical data archival
- Test data deletion and cleanup

### Performance Testing

While not part of correctness properties, performance tests should verify:
- Score calculation completes within 2 seconds (Requirement 10.3)
- Label parsing completes within 5 seconds
- Synchronization completes within 10 seconds
- API response times under load

### Testing Priority

**Critical Path (Must Test)**:
1. Score range invariant (Property 5)
2. Dynamic scoring based on intake (Properties 6, 7, 8)
3. Goal-based differentiation (Properties 13, 14, 15)
4. Temporal isolation (Property 9)
5. Data consistency (Property 34)

**High Priority**:
- All parsing properties (1-4)
- All intake tracking properties (22-24)
- Profile management (12, 16, 17)
- Error handling for all services

**Medium Priority**:
- Explanation and insight properties (18-21)
- Balance and guidance properties (25-28)
- Synchronization properties (33, 35)

**Lower Priority** (but still valuable):
- UI-related properties (chronological display, consistency)
- Performance benchmarks
- Edge case unit tests
