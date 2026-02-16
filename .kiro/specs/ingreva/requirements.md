# Requirements Document: Ingreva - Intelligent Ingredient Evaluator

## Introduction

Ingreva is a Generative AI-powered platform that simplifies complex food ingredient labels and converts them into easy-to-understand health insights. The system provides dynamic, personalized food scoring based on the user's daily intake, health goals, and body needs. Unlike static nutrition apps, Ingreva adapts its recommendations throughout the day, ensuring that food scores reflect what the user's body actually needs at that moment.

## Glossary

- **Ingreva_System**: The complete platform including ingredient parsing, scoring engine, and user interface
- **Food_Item**: Any packaged food product with an ingredient label that can be scanned or entered
- **Health_Score**: A numerical value from 0 to 100 indicating how suitable a food item is for the user at the current moment
- **Daily_Intake**: The cumulative record of all food items consumed by a user within a single calendar day
- **User_Profile**: A collection of user-specific data including health goals, body metrics, and dietary preferences
- **Health_Goal**: A user-defined objective such as weight loss, weight gain, muscle building, or maintenance
- **Ingredient_Label**: The list of ingredients and nutritional information printed on packaged food products
- **Scoring_Engine**: The component that calculates health scores based on daily intake and user profile
- **Daily_Reset**: The process of clearing daily intake data at the start of each new calendar day

## Requirements

### Requirement 1: Ingredient Label Processing

**User Story:** As a consumer, I want to scan or input food ingredient labels, so that I can understand what I'm eating without decoding complex chemical names.

#### Acceptance Criteria

1. WHEN a user scans a food label, THE Ingreva_System SHALL extract all ingredient names and nutritional information
2. WHEN ingredient names contain technical or chemical terms, THE Ingreva_System SHALL translate them into plain language descriptions
3. WHEN nutritional information is extracted, THE Ingreva_System SHALL parse serving size, calories, macronutrients, and micronutrients
4. IF a label cannot be read or parsed, THEN THE Ingreva_System SHALL prompt the user for manual input or a clearer image
5. THE Ingreva_System SHALL store the parsed ingredient data for use in scoring calculations

### Requirement 2: Dynamic Food Scoring

**User Story:** As a health-conscious user, I want food scores that reflect my current nutritional needs, so that I can make informed decisions based on what I've already eaten today.

#### Acceptance Criteria

1. WHEN a user requests a score for a Food_Item, THE Scoring_Engine SHALL calculate a Health_Score between 0 and 100
2. WHEN calculating a Health_Score, THE Scoring_Engine SHALL consider the user's Daily_Intake up to that moment
3. WHEN a user has consumed high amounts of a specific nutrient, THE Scoring_Engine SHALL lower scores for foods high in that same nutrient
4. WHEN a user has consumed low amounts of a specific nutrient, THE Scoring_Engine SHALL increase scores for foods containing that nutrient
5. THE Scoring_Engine SHALL ensure that identical Food_Items can receive different Health_Scores at different times of the same day

### Requirement 3: Daily Reset Mechanism

**User Story:** As a user, I want each day to start fresh, so that yesterday's choices don't unfairly penalize today's food scores.

#### Acceptance Criteria

1. WHEN a new calendar day begins in the user's timezone, THE Ingreva_System SHALL reset the Daily_Intake to empty
2. WHEN calculating Health_Scores, THE Scoring_Engine SHALL only consider food consumed within the current calendar day
3. THE Ingreva_System SHALL preserve historical daily intake data for trend analysis without affecting current day scoring
4. WHEN a user views their food history, THE Ingreva_System SHALL display data organized by calendar day

### Requirement 4: Personalized User Profiles

**User Story:** As a user with specific health goals, I want the system to understand my objectives, so that food recommendations align with what I'm trying to achieve.

#### Acceptance Criteria

1. WHEN a user creates a profile, THE Ingreva_System SHALL collect health goals, body metrics, and dietary preferences
2. THE Ingreva_System SHALL support multiple Health_Goal types including weight loss, weight gain, muscle building, and maintenance
3. WHEN calculating Health_Scores, THE Scoring_Engine SHALL adjust scores based on the user's active Health_Goal
4. WHEN a user updates their User_Profile, THE Scoring_Engine SHALL immediately apply the new parameters to future score calculations
5. THE Ingreva_System SHALL allow users to modify their Health_Goal at any time

### Requirement 5: Goal-Based Score Differentiation

**User Story:** As a user, I want to see scores that match my personal goals, so that the same food can be rated differently for me than for someone with different objectives.

#### Acceptance Criteria

1. WHEN two users with different Health_Goals scan the same Food_Item, THE Scoring_Engine SHALL produce different Health_Scores
2. WHEN a Food_Item is high in calories and fats, THE Scoring_Engine SHALL assign higher scores for users with weight gain goals
3. WHEN a Food_Item is high in calories and fats, THE Scoring_Engine SHALL assign lower scores for users with weight loss goals
4. WHEN a Food_Item is high in protein, THE Scoring_Engine SHALL assign higher scores for users with muscle building goals
5. THE Scoring_Engine SHALL ensure score differentiation is based on nutritional alignment with the user's Health_Goal

### Requirement 6: Health Insight Generation

**User Story:** As a consumer confused by ingredient labels, I want clear explanations of what ingredients mean for my health, so that I can make informed dietary decisions.

#### Acceptance Criteria

1. WHEN a Health_Score is displayed, THE Ingreva_System SHALL provide a plain language explanation of the score
2. WHEN displaying ingredient information, THE Ingreva_System SHALL highlight ingredients that positively or negatively impact the user's Health_Goal
3. WHEN a Food_Item receives a low Health_Score, THE Ingreva_System SHALL explain which nutrients or ingredients caused the low score
4. WHEN a Food_Item receives a high Health_Score, THE Ingreva_System SHALL explain why it's a good choice at that moment
5. THE Ingreva_System SHALL present health insights in language accessible to non-experts

### Requirement 7: Daily Intake Tracking

**User Story:** As a user, I want to track what I've eaten throughout the day, so that I can see how my choices affect future food scores.

#### Acceptance Criteria

1. WHEN a user scans or logs a Food_Item, THE Ingreva_System SHALL add it to the Daily_Intake
2. WHEN a Food_Item is added to Daily_Intake, THE Ingreva_System SHALL record the timestamp, nutritional content, and serving size
3. WHEN a user views their Daily_Intake, THE Ingreva_System SHALL display all consumed items in chronological order
4. WHEN a user removes a Food_Item from Daily_Intake, THE Scoring_Engine SHALL recalculate subsequent Health_Scores
5. THE Ingreva_System SHALL allow users to edit serving sizes for logged Food_Items

### Requirement 8: Scoring Scale Consistency

**User Story:** As a user, I want to understand what food scores mean, so that I can quickly decide whether to eat something.

#### Acceptance Criteria

1. THE Scoring_Engine SHALL use a consistent scale from 0 to 100 for all Health_Scores
2. WHEN a Health_Score is 0, THE Ingreva_System SHALL indicate the Food_Item is not a good choice at that moment
3. WHEN a Health_Score is 100, THE Ingreva_System SHALL indicate the Food_Item is an excellent choice at that moment
4. WHEN a Health_Score is between 0 and 100, THE Ingreva_System SHALL provide proportional guidance on food suitability
5. THE Ingreva_System SHALL display Health_Scores with clear visual indicators such as color coding or progress bars

### Requirement 9: Nutritional Balance Guidance

**User Story:** As a user, I want the system to guide me toward nutritional balance, so that I maintain a healthy diet without feeling restricted.

#### Acceptance Criteria

1. WHEN a user has consumed imbalanced nutrients, THE Scoring_Engine SHALL increase scores for foods that restore balance
2. WHEN a user has maintained good nutritional balance, THE Scoring_Engine SHALL maintain consistent scoring patterns
3. THE Ingreva_System SHALL avoid penalizing occasional indulgences when overall daily balance is maintained
4. WHEN providing recommendations, THE Ingreva_System SHALL focus on balance rather than restriction
5. THE Ingreva_System SHALL consider macronutrient ratios appropriate for the user's Health_Goal

### Requirement 10: Real-Time Score Updates

**User Story:** As a user, I want food scores to update immediately after I log a meal, so that my next food choice reflects my current nutritional state.

#### Acceptance Criteria

1. WHEN a Food_Item is added to Daily_Intake, THE Scoring_Engine SHALL immediately recalculate scores for all other foods
2. WHEN a user requests a Health_Score, THE Scoring_Engine SHALL use the most current Daily_Intake data
3. THE Ingreva_System SHALL complete score calculations within 2 seconds of a Daily_Intake update
4. WHEN multiple Food_Items are logged in quick succession, THE Scoring_Engine SHALL process them in chronological order
5. THE Ingreva_System SHALL ensure score consistency across all user interface components

### Requirement 11: Data Privacy and Security

**User Story:** As a user, I want my health data to be private and secure, so that I can trust the platform with sensitive information.

#### Acceptance Criteria

1. THE Ingreva_System SHALL encrypt all User_Profile data at rest and in transit
2. THE Ingreva_System SHALL not share user data with third parties without explicit consent
3. WHEN a user deletes their account, THE Ingreva_System SHALL permanently remove all associated data within 30 days
4. THE Ingreva_System SHALL allow users to export their data in a standard format
5. THE Ingreva_System SHALL comply with applicable data protection regulations

### Requirement 12: Multi-Platform Accessibility

**User Story:** As a user, I want to access Ingreva on multiple devices, so that I can track my food intake wherever I am.

#### Acceptance Criteria

1. THE Ingreva_System SHALL provide a mobile application for iOS and Android devices
2. THE Ingreva_System SHALL provide a web application accessible from desktop browsers
3. WHEN a user logs in on a different device, THE Ingreva_System SHALL synchronize Daily_Intake and User_Profile data
4. THE Ingreva_System SHALL maintain data consistency across all platforms
5. WHEN network connectivity is unavailable, THE Ingreva_System SHALL allow offline food logging with synchronization upon reconnection
