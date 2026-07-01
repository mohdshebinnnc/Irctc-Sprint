# AI Feature Specification: Smart Waitlist Predictor & Alternative Train Recommendation Engine

This document provides the executive and technical specifications for the Smart Waitlist Predictor & Alternative Train Recommendation Engine, an enterprise-grade machine learning system designed to help passengers make informed decisions when booking waitlisted tickets on the IRCTC platform.

---

## Executive Summary
Waitlists are a major source of travel uncertainty for millions of Indian Railway passengers. On high-demand routes, general category seats sell out weeks in advance, leaving passengers in queueing status (e.g., GNWL, RLWL, PQWL) with no clear indication of whether their tickets will be confirmed before departure. 

The **Smart Waitlist Predictor & Alternative Train Recommendation Engine** addresses this challenge by providing real-time, highly accurate confirmation probability percentages directly inside the booking interface. Furthermore, when the system predicts a low probability of confirmation, it uses vector embeddings to dynamically recommend alternative trains, adjacent travel dates, or connecting route options. This feature improves the user experience and increases conversion rates by offering viable alternatives instead of a dead-end waitlist.

## Business Problem
Waitlisted tickets require passengers to lock up capital without a guarantee of travel. When a ticket fails to confirm, it is automatically cancelled at chart preparation time (typically 4 hours before train departure), causing disruption to travel plans. 

This uncertainty leads to several negative business outcomes:
- **Erosion of Customer Trust**: Frustrated by waitlist uncertainty, users turn to third-party travel platforms that offer basic probability metrics or alternative modes of transport (e.g., budget airlines or buses).
- **High Operational Support Load**: Thousands of customer support queries daily concern waitlist status and confirmation probability.
- **Revenue Leakage**: When passengers see a "Waitlist" status with no clear alternatives, they abandon the booking flow, leading to lost transactions.

### Related Part A Problems
- **Problem 1 (Tatkal Booking Crash)**: Traffic surges occur partly because users are desperate to secure confirmed Tatkal tickets due to failing to book general tickets early, or because their general waitlisted tickets have a low chance of confirmation.
- **Problem 2 (Search Filter Reliability)**: A lack of smart search and filtering means users struggle to locate alternative trains with confirmed availability on their own.
- **Problem 6 (Cryptic Refund Tracking)**: Legions of cancellations due to unconfirmed waitlisted tickets trigger the complex refund flow, overloading downstream payment systems.

## Product Vision
Our vision is to turn the booking search results page from a static grid of train availability numbers into an interactive advisor. We will provide passengers with clear, data-driven confirmation predictions (e.g., *"85% Chance of Confirmation"*), reducing travel anxiety. When a confirmation chance is low, the platform will act as a routing guide, suggesting nearby dates or connecting train stations to ensure passengers reach their destinations.

---

## User Journey

### 1. Discovery and Search Results Screen
The user searches for a train from New Delhi (NDLS) to Mumbai Central (BCT) for a date two weeks in the future. The search results screen displays a list of trains. Next to trains showing "WL" (Waitlist) status, a colored badge displays the confirmation probability:
- **Green Badge**: "92% Chance of Confirmation"
- **Orange Badge**: "54% Chance of Confirmation"
- **Red Badge**: "12% Chance of Confirmation"

Hovering over the badge opens a tooltip with a detailed breakdown: *"Based on historical booking trends for this train, season (monsoon), and day of the week (Friday), tickets at this waitlist position historically confirm."*

### 2. Selection and Alternative Recommendations
The user selects a train with a "12% Chance of Confirmation." Upon selection, a bottom sheet slides up on mobile (or a sidebar panel expands on desktop) titled **"Smart Alternatives for Your Journey"**:
- **Adjacent Date**: *"Train 12952 has 8 confirmed seats available on July 3 (1 day later)."*
- **Connecting Train**: *"Take Train 12926 to Vadodara (Confirmed), transfer to Train 12902 to Mumbai (Confirmed). Total travel time increases by 1.5 hours."*
- **Alternative Train Class**: *"Sleeper class is waitlisted, but 3AC class on the same train has 14 seats available."*

### 3. Booking and Post-Purchase Tracking
The user chooses one of the confirmed alternative recommendations and completes the booking, securing a ticket. If they decide to proceed with the original waitlisted ticket, the confirmation tracker remains active in their profile's "My Bookings" section. It updates daily as chart preparation approaches, alerting them via push notification if the probability drops below a threshold (e.g., from Medium to Low), allowing them to cancel and book an alternative before it is too late.

---

## Model Choice

The backend uses a hybrid architecture combining a gradient-boosted decision tree model for numerical classification and a sentence transformer model for semantic route recommendation:

### 1. Classification Model: LightGBM (Light Gradient Boosting Machine)
We select **LightGBM** as the core model for predicting waitlist confirmation probabilities.
- **Why LightGBM?**: 
  - **Tabular Data Efficiency**: Waitlist prediction relies on structured tabular data (historical PNR parameters, waitlist numbers, season, station pairs). Gradient-boosted decision trees consistently outperform deep learning models on structured tabular datasets.
  - **Low Latency**: LightGBM uses leaf-wise tree growth, which results in faster training and execution times than standard XGBoost. The trained model can perform inference in under 5 milliseconds, which is critical for serving millions of search results.
  - **Memory Efficiency**: LightGBM utilizes histogram-based algorithms, allowing the model to run on smaller server instances and scale efficiently under high concurrency.
  - **Handling Categorical Features**: LightGBM supports categorical features natively, avoiding the dimensionality expansion associated with one-hot encoding for hundreds of station codes.

### 2. Recommendation Model: Sentence Transformers (All-MiniLM-L6-v2)
For alternative route generation, we select **Sentence Transformers** to build a vector database of transit routes.
- **Why Sentence Transformers?**:
  - **Semantic Route Encoding**: Train routes, station linkages, schedules, and geographical configurations are vectorized into dense embeddings.
  - **Fast Cosine Similarity Lookup**: When a primary route is waitlisted, the engine converts the query into a target vector and performs a fast similarity search in Qdrant (vector database) to find alternate geographical routings (e.g., connecting via Vadodara or Ratlam) that have confirmed availability.

---

## AI Architecture

```
+-----------------------------------------------------------------------------+
|                             KONG API GATEWAY                                |
+-----------------------------------------------------------------------------+
                                       |
                                       v
+-----------------------------------------------------------------------------+
|                          PREDICTION ROUTER / CACHE                          |
|  - Check Redis Cache for pre-calculated Train-Date-WL probabilities.         |
|  - If cache hit: return immediately.                                         |
|  - If cache miss: route to Inference Engine.                                 |
+-----------------------------------------------------------------------------+
                                       |
                 +---------------------+---------------------+
                 |                                           |
                 v                                           v
+---------------------------------+         +---------------------------------+
|   LIGHTGBM PREDICTOR SERVICE    |         |   ROUTE RECOMMENDATION ENGINE   |
|   - Inputs: PNR details, WL     |         |   - Vector similarity search    |
|     numbers, date, train.       |         |     in Qdrant database.         |
|   - Outputs: Confirmation %     |         |   - Filter by real-time seats   |
+---------------------------------+         +---------------------------------+
                 |                                           |
                 +---------------------+---------------------+
                                       |
                                       v
+-----------------------------------------------------------------------------+
|                          POST-PROCESSING ENGINE                             |
|  - Confidence Scorer (High / Medium / Low / Fallback).                      |
|  - Safety Moderation (Verify alternative connection transfer times).        |
|  - JSON Payload Formatter.                                                  |
+-----------------------------------------------------------------------------+
```

### 1. Caching Layer
Redis is deployed to cache predictions. For any given `{train_number, travel_date, current_waitlist_number, quota}`, the confirmation probability is highly static over short intervals. The prediction service caches inference responses for 10 minutes. This reduces the inference load on the LightGBM models by 85% during peak traffic windows.

### 2. Inference Layer
The LightGBM models run in a Python-based FastAPI microservice. The service is containerized on Kubernetes and auto-scales based on incoming queue metrics. Under peak loads, the inference service maintains a horizontal scale of up to 50 replica pods.

### 3. Moderation & Safety Layer
For connecting train recommendations, the system enforces a safety window. It checks the scheduled arrival of Train A and the departure of Train B at the transfer station. The system will not recommend a connection unless there is a minimum transfer window of 60 minutes and a maximum of 240 minutes, protecting passengers from missing connections due to minor delays.

### 4. Confidence Scoring and Fallback
If the LightGBM model outputs a prediction with low statistical confidence (e.g., during major holiday periods like Diwali where travel patterns change unpredictably, indicated by a model prediction variance score > 0.15), the system triggers a fallback. In this state, the prediction badge is hidden, and the UI displays the standard historical confirmation average for that route without the predictive probability, preventing misleading recommendations.

---

## Data Requirements

The accuracy of the prediction model depends on a continuous pipeline of historical and real-time data.

### 1. Ingested Data Sources
- **Historical PNR Database**: Anonymized records of 5 years of passenger bookings, tracking the initial waitlist number, class, quota, booking date, and final chart confirmation status.
- **Waitlist History Logs**: Daily snapshots of waitlist movements for every train, enabling the model to learn the rate of queue decay (cancellation speed).
- **Train Occupancy History**: Historical data on seat occupancy rates at different stations along a route.
- **Real-Time Delay Feeds**: Daily feeds of train delay statistics, which influence cancellation behaviors (passengers are more likely to cancel waitlisted tickets on trains with persistent delays).
- **Seasonal Calendars**: Mapping of major national holidays, school vacations, and monsoon periods that impact travel demand.

### 2. Schema Specification (Inference Input Feature Map)
```json
{
  "train_number": "integer",
  "source_station": "string",
  "destination_station": "string",
  "class_code": "string",
  "quota_code": "string",
  "travel_date": "string (YYYY-MM-DD)",
  "booking_date": "string (YYYY-MM-DD)",
  "initial_waitlist_position": "integer",
  "current_waitlist_position": "integer",
  "day_of_week": "integer (0-6)",
  "days_until_departure": "integer",
  "is_holiday_season": "boolean",
  "historical_delay_minutes_avg": "float"
}
```

### 3. Privacy, Storage, and Retention Policies
- **Anonymization**: All PNR identifiers, names, phone numbers, and payment details are stripped before ingestion into the training data warehouse (BigQuery). The model only receives demographic features (e.g., age, gender) and route codes.
- **Storage**: BigQuery serves as the primary analytics data warehouse. Training snapshots are stored in secure GCS buckets. Active inference features are queried from an online feature store (Feast) running on Redis.
- **Retention**: Historical booking records are retained for 7 years to train models on long-term seasonal cycles (e.g., holiday demand patterns). Real-time delay feeds are pruned after 90 days.

---

## API Design

### 1. Predict Waitlist Confirmation Probability
- **Endpoint**: `POST /api/v2/ai/predict-confirmation`
- **Authentication**: Bearer JWT Token representing authenticated user session.
- **Request Schema**:
  ```json
  {
    "train_number": 12952,
    "source": "NDLS",
    "destination": "BCT",
    "class_code": "3AC",
    "quota": "GN",
    "travel_date": "2026-07-15",
    "current_wl": 24
  }
  ```
- **Response Schema**:
  ```json
  {
    "train_number": 12952,
    "current_wl": 24,
    "probability": 0.825,
    "confidence_level": "HIGH",
    "insights": "Historically, 8 out of 10 passengers with this waitlist position on this train are confirmed.",
    "model_version": "lgb-v2.1.4",
    "timestamp": "2026-07-01T10:10:46Z"
  }
  ```
- **Status Codes**:
  - `200 OK`: Successful prediction generated.
  - `400 Bad Request`: Missing or invalid input parameter formats.
  - `401 Unauthorized`: Missing or expired session authorization header.
  - `422 Unprocessable Entity`: Data inputs out of model bounds.
- **Latency Target**: P95 latency must remain < 80ms under concurrent loads.

### 2. Retrieve Alternate Recommendations
- **Endpoint**: `POST /api/v2/ai/recommend-alternatives`
- **Request Schema**:
  ```json
  {
    "source": "NDLS",
    "destination": "BCT",
    "travel_date": "2026-07-15",
    "train_number": 12952,
    "class_code": "3AC"
  }
  ```
- **Response Schema**:
  ```json
  {
    "query_train_number": 12952,
    "recommendations": [
      {
        "type": "CLASS_UPGRADE",
        "train_number": 12952,
        "class_code": "2AC",
        "seats_available": 14,
        "fare_difference": 620.00,
        "probability": 1.0
      },
      {
        "type": "ADJACENT_DATE",
        "train_number": 12952,
        "travel_date": "2026-07-16",
        "class_code": "3AC",
        "seats_available": 8,
        "fare_difference": 0.00,
        "probability": 1.0
      },
      {
        "type": "CONNECTING_ROUTE",
        "connection_station": "BRC",
        "segment_1": {
          "train_number": 12926,
          "departs": "08:30",
          "class_code": "3AC",
          "status": "AVAILABLE",
          "seats": 12
        },
        "segment_2": {
          "train_number": 12902,
          "departs": "14:15",
          "class_code": "3AC",
          "status": "AVAILABLE",
          "seats": 5
        },
        "layover_minutes": 105,
        "probability": 1.0
      }
    ]
  }
  ```
- **Latency Target**: P95 latency must remain < 150ms.

---

## UI Integration

The prediction metrics are integrated directly into the train availability cards to avoid disrupting the core booking flow:

1. **Prediction Badges**: Rendered directly next to the availability status text. If a train status is "WL 24", a badge displays:
   - *Text*: "82% Confirm Chance"
   - *Coloring*: Tailwind-equivalent variables are mapped to HSL values (`hsl(142, 70%, 45%)` for green, `hsl(35, 90%, 50%)` for orange, and `hsl(0, 85%, 60%)` for red).
2. **Interactive Tooltips**: Tapping or hovering on the prediction badge opens a tooltip card. This card provides a human-readable explanation, helping users understand that the prediction is based on historical patterns rather than a simple guess.
3. **Smart Alternatives Slide-Up Panel**: If a user selects a train with a confirmation probability below 40%, a bottom sheet slides up on mobile devices. The layout displays:
   - A header: *"This waitlist has a low chance of confirmation. We recommend checking these confirmed alternatives."*
   - Cards displaying alternative classes, adjacent dates, or connecting routes. Each card has a prominent, single-click "Switch Train" action button.
4. **Accessibility (WCAG 2.1 AA)**:
   - Color is never used as the sole indicator of status. The text explicitly states the percentage and confidence label.
   - The tooltips are accessible via keyboard focus events, and the alternate slide-up panel has the ARIA role `role="dialog"` with immediate focus trapping.

---

## Confidence Strategy

To build user trust, the UI adjusts its presentation based on the prediction model's confidence scoring:

| Confidence Level | Criteria | UI Display | Action Plan |
| :--- | :--- | :--- | :--- |
| **High Confidence** | Model output variance < 0.05; data coverage for station-pair > 98%. | Color-coded probability percentage badge (e.g., "82% Chance"). | Display prediction, detailed tooltip, and recommend alternatives if probability is low. |
| **Medium Confidence** | Model output variance between 0.05 and 0.12. | Neutral gray badge with text (e.g., "Medium Confirm Chance"). | Display prediction, add a disclaimer in the tooltip: *"Predictions are subject to holiday demand fluctuations."* |
| **Low Confidence** | Model output variance > 0.12; missing historical features. | No percentage badge shown. Shows: "Prediction Unavailable." | Fall back to displaying the 3-year historical confirmation average for the route with a note. |
| **No Prediction** | Critical network connection failures or missing train schedule updates. | Standard availability grid with no prediction elements. | Fall back to standard availability UI. Log warning to monitoring systems. |

---

## Monitoring and Observability

We implement continuous monitoring to track prediction accuracy and model drift:

1. **Prediction Metrics Tracking**:
   - **Precision**: Out of all tickets predicted to confirm (prob > 80%), how many actually reached confirmed status. Target: > 94%.
   - **Recall**: Out of all waitlisted tickets that ended up confirming, how many did the model predict would confirm. Target: > 90%.
   - **Accuracy**: General mean squared error (MSE) between predicted probability and actual confirmation outcomes. Target: < 0.08.
   - **False Positives**: Tickets predicted to confirm with high probability that remained waitlisted. Target: < 3%.
2. **Model Drift Monitoring**:
   - Evaluate model predictions weekly against actual confirmation outcomes.
   - Monitor the population stability index (PSI) of input features (such as sudden shifts in cancellation rates on specific routes). If the PSI exceeds 0.2, trigger an automated pipeline rebuild and model retraining job in Kubeflow.
3. **Inference Performance Logs**:
   - Log latency metrics for the prediction endpoint. Alert engineering teams if P95 latency exceeds 120ms for more than 5 consecutive minutes.

---

## Risks

- **Model Bias**: During peak festival seasons (e.g., Diwali or Holi), passenger travel patterns change significantly. The model, trained mostly on standard weeks, might over-predict confirmation chances. Mitigation: Train a dedicated "Festival Model" utilizing holiday calendars and apply it during key dates.
- **Hallucinations in Connection Routing**: The recommendation model might suggest alternative connecting routes that are geographically impractical or violate railway transfer regulations. Mitigation: Validate all connecting recommendations against a static, verified station routing table before showing them to users.
- **Regulatory Compliance**: The Ministry of Railways may require explanation of why certain tickets are predicted to confirm over others. Mitigation: Use SHAP (SHapley Additive exPlanations) values to output feature attribution scores, providing auditability for predictions.
- **User Disappointment**: If a passenger buys a waitlisted ticket based on an 85% confirmation prediction and it fails to confirm, they may feel misled. Mitigation: Clarify in the UI that predictions are statistical probabilities rather than guarantees, and offer a single-click insurance purchase option for low-prediction bookings.

---

## Rollout Plan

We follow a 4-phase rollout plan to ensure system stability and prediction accuracy:

### Phase 1: Internal Testing & Shadow Mode (14 Days)
- Deploy the LightGBM models to production in "Shadow Mode."
- The API gateway routes 100% of searches to the prediction model, logging predictions internally, but the frontend UI remains unchanged.
- Analyze prediction accuracy against actual outcomes after 14 days.

### Phase 2: Pilot Release (30 Days)
- Enable the UI prediction badges for 5% of logged-in users booking tickets on a single high-traffic route (New Delhi to Mumbai Central).
- Maintain a control group (5% of users who see no predictions) to evaluate the impact on bookings.
- Monitor customer support queries and UI error rates.

### Phase 3: A/B Testing & Expansion (30 Days)
- Scale the prediction badges to 25% of users across 10 high-traffic routes.
- Run an A/B test comparing the behavior of users who see prediction badges versus those who do not.
- Track conversion rates, search loads, and user interaction with alternative recommendations.

### Phase 4: Full Production Rollout (14 Days)
- Scale the feature to 50%, then 100% of all routes.
- Deploy the retrained models based on feedback from the pilot phases.
- Establish automated alerting for precision drops and API latency spikes.

---

## Success Metrics

To measure the success of the Smart Waitlist Predictor, we track the following 10 key performance indicators:

1. **Checkout Conversion Rate**: 12% increase in checkout conversions for waitlisted searches.
2. **Alternative Recommendation CTR**: > 18% click-through rate on alternate recommendations.
3. **Search Abandonment Rate**: 25% reduction in search page exits when encountering waitlists.
4. **Time-to-Book for Waitlists**: Average booking time reduced by 30 seconds due to clearer decision path.
5. **Support Ticket Volume**: 40% reduction in waitlist confirmation inquiries.
6. **Cancellation Ticket Rate**: 15% reduction in subsequent cancellations of waitlisted tickets.
7. **Model Prediction Precision**: Maintained > 94% weekly.
8. **Inference Latency P95**: < 100ms.
9. **User Retention Rate**: 8% increase in repeat bookings from users who interacted with high-probability predictions.
10. **A/B Test Revenue Impact**: Measured increase in ticket commission revenues on pilot routes.
