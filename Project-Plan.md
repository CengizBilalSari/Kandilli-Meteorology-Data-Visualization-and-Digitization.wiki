This product is a **visual exploration platform** built on **hourly temperature data covering roughly 70–80 years for a single location**. The goal is **not prediction**, but helping users explore long-term thermal behavior through interactive visual analysis, flexible time filtering, threshold-based categorization, and pattern discovery.

The platform will be organized into **separate tabs**, each focused on one analysis theme.

---

# 1. Core Data Assumptions

* The source data consists of **hourly temperature observations**.
* From hourly data, the system will derive:

  * **daily average temperature**
  * **daily minimum temperature**
  * **daily maximum temperature**
* All visualizations and analyses will be based on these derived daily metrics, while preserving the option to aggregate them into:

  * daily
  * weekly
  * monthly
  * seasonal
  * yearly scales

The product will prioritize **visual exploration and interpretability** over advanced statistical modeling.

---

# 2. General Product Principles

* The application will be structured as **multiple tabs**, each representing a different analysis lens.
* Users should be able to:

  * choose a time interval
  * select aggregation scale
  * choose one or more months if needed
  * explore results interactively
* The platform should emphasize:

  * intuitive visual storytelling
  * heat-based and color-based exploration
  * comparison between periods
  * threshold-based interpretation
  * pattern discovery over time

The project should feel closer to an **interactive climate exploration dashboard** than to a traditional analytics panel.

---

# 3. Temperature Category Framework

The system will use **user-defined threshold bands** to classify days based on temperature behavior. These categories will be configurable, but the following baseline structure is recommended.

## 3.1 Daily Average Temperature Categories

Recommended default ranges:

* **Cold Day**: below 0°C
* **Cool Day**: 0°C to 10°C
* **Warm Day**: 10°C to 25°C
* **Summer-like Day**: above 25°C

This is a strong default because daily average temperature reflects the **overall thermal character of the day**, not just a short peak.

---

## 3.2 Daily Maximum Temperature Categories

Recommended default ranges:

* **Cold Maximum**: below 5°C
* **Mild Maximum**: 5°C to 20°C
* **Hot Day**: 20°C to 30°C
* **Extreme Heat Day**: above 30°C

Optional stricter version for hotter climates:

* **Hot Day**: 25°C to 35°C
* **Extreme Heat Day**: above 35°C

Daily maximum temperature is useful for showing **daytime heat intensity** and detecting extreme heat events.

---

## 3.3 Daily Minimum Temperature Categories

Recommended default ranges:

* **Freezing Night**: below 0°C
* **Cold Night**: 0°C to 10°C
* **Mild Night**: 10°C to 20°C
* **Warm Night / Tropical Night**: above 20°C

Daily minimum temperature is especially valuable for understanding:

* nighttime warming
* heat persistence
* reduced nighttime cooling
* uncomfortable heat periods

---

## 3.4 Threshold Configuration

The system should allow threshold definitions for:

* daily average temperature
* daily minimum temperature
* daily maximum temperature

These thresholds will be:

* defined by the team
* editable in the interface or config
* used consistently across multiple tabs

The system should visually explain which thresholds are active.

---

# 4. Seasonal Onset Detection Logic

The platform should support **visual season boundary detection** rather than rigid calendar-based seasons.

## Recommended approaches

### Option A — Consecutive Days Rule

A season begins when temperature exceeds or falls below a selected threshold for **X consecutive days**.

Example:

* warm season starts when daily average temperature stays above 15°C for 7 consecutive days
* cool season starts when daily average temperature stays below 10°C for 7 consecutive days

This method is intuitive and easy to explain in a demo.

### Option B — Moving Average Rule

A season begins when a **moving average** crosses a threshold.

Example:

* 7-day moving average crosses above 15°C → warm season starts
* 7-day moving average crosses below 10°C → cool season starts

This is visually cleaner and less noisy.

## Recommended requirement

The product should support at least one of these methods, and ideally allow switching between them.

---

# 5. Tab Structure and Functional Requirements

## Tab 1 — Warming Chart With Different Scales

### Purpose

Allow users to explore temperature behavior across different time scales and selected intervals.

### Functional Requirements

* Users can choose:

  * start date
  * end date
  * aggregation scale: daily / weekly / monthly / seasonal / yearly
* Users can optionally filter by specific months:

  * single month
  * multiple months
  * seasonal groupings such as June–August or December–February
* Users can choose the metric:

  * daily average temperature
  * daily minimum temperature
  * daily maximum temperature

### What this tab should help detect

* long-term warming tendency
* differences between decades
* whether recent years sit above historical norms
* whether warming is more visible in specific months or seasons

### Visual direction

This tab should be the most flexible exploration area, centered around:

* line charts
* smoothed trend lines
* anomaly overlays
* multi-period comparison

---

## Tab 2 — Shift in Seasonal Onset

### Purpose

Identify and visualize how the start and end of warm, cool, summer-like, or winter-like periods have changed over time.

### Functional Requirements

* Detect seasonal onset and offset using:

  * consecutive days above/below threshold, or
  * moving average threshold crossing
* Allow users to choose:

  * metric type: daily average / min / max
  * threshold band
  * number of consecutive days or moving average window
* Show season start and end dates by year
* Show changes in season duration over time
* Show whether the number of summer-like or winter-like days is increasing

### What this tab should help detect

* whether warm periods are starting earlier
* whether cool periods are ending later
* whether summer-like periods are lasting longer
* whether transitional seasons are shrinking

### Visual direction

This tab should emphasize:

* calendar-based views
* slope-like time trends for start/end dates
* duration comparisons across decades
* color-based seasonal blocks

---

## Tab 3 — Increase in Extreme Heat / Cool

### Purpose

Show how threshold-based extreme temperature behavior changes over time.

### Functional Requirements

* Allow users to define threshold values separately for:

  * average temperature
  * minimum temperature
  * maximum temperature
* Compute:

  * number of days above threshold
  * number of days below threshold
  * hottest 5% and coldest 5% frequency
  * longest consecutive run above threshold
  * longest consecutive run below threshold
* Support annual and seasonal views

### What this tab should help detect

* whether extreme heat is becoming more frequent
* whether extreme cold is becoming less frequent
* whether extreme periods are becoming more persistent
* whether nighttime heat is increasing

### Visual direction

This tab should feel event-focused and high-impact:

* threshold exceedance timelines
* event cards
* ranked years
* run-length visualizations
* percentile-based heat strips

---

## Tab 4 — Change in Variability

### Purpose

Show whether temperature is becoming more volatile, more unstable, or more uneven across the year.

### Functional Requirements

* Measure variability using visual metrics such as:

  * within-year standard deviation
  * monthly spread
  * daily range distributions
  * variability by season
* Allow separate analysis for:

  * average temperature
  * minimum temperature
  * maximum temperature
* Compare earlier vs later decades

### What this tab should help detect

* whether temperature fluctuations are increasing
* whether some seasons are becoming less stable
* whether daily or seasonal ranges are widening or narrowing
* whether certain decades show more irregular behavior

### Visual direction

This tab should be visually exploratory rather than overly technical:

* distribution plots
* decade comparison ribbons
* spread bands
* seasonal stability maps
* range heatmaps

---

## Tab 5 — Cyclicality / Pseudo-Cyclicality

### Purpose

Explore whether the data shows repeating multi-year patterns, decade-level similarity, or apparent cycles alongside an overall warming direction.

### Functional Requirements

* Support visual exploration of:

  * possible 5–10 year oscillation-like behavior
  * similarity between periods
  * recurring thermal patterns across decades
* Compare repeating shapes rather than focusing only on statistical significance
* Include smoothing and multi-year grouping views
* Allow visual comparison of different decades or moving windows

### What this tab should help detect

* whether certain periods resemble one another
* whether patterns recur but at higher temperature levels
* whether there is a repeating rhythm beneath the upward drift
* whether the system shows cyclic behavior or regime drift

### Visual direction

This tab should focus on pattern recognition:

* decade comparison overlays
* similarity heatmaps
* rolling-window pattern views
* wave-like smoothed trend displays
* recurring motif comparisons

This tab should remain **visual and interpretive**, not deeply statistical.

---

# 6. Preferred Analytical Style

The project should emphasize:

* **visual exploration over formal statistical proof**
* **interpretable heuristics over complex modeling**
* **interactive graphics over dense tables**
* **comparative storytelling over isolated charts**

Useful analytical methods may include:

* rolling averages
* threshold-based classification
* percentile-based comparison
* calendar visualizations
* trend overlays
* decade grouping
* similarity maps
* heat-based encodings

The experience should help users **see patterns first**, then interpret them.

---

# 7. Recommended Global Controls

Across all tabs, the product should eventually support a shared control model:

* date range selector
* metric selector:

  * average
  * min
  * max
* aggregation selector:

  * daily
  * weekly
  * monthly
  * seasonal
  * yearly
* month filter
* threshold preset selector
* smoothing toggle
* compare mode toggle

This will create consistency across tabs.

---

# 8. Design Philosophy

The UI should feel:

* visual
* clean
* high-signal
* exploratory
* presentation-friendly

Preferred visual language:

* line charts for trend
* gradient heatmaps for temporal density
* seasonal color bands
* threshold-colored bars
* decade comparison layers
* cards for key findings

Avoid making the product look like a purely technical meteorology console. It should be understandable to a broader audience while still being rich enough for deeper exploration.

---

# 9. Final Product Summary

This project is an **interactive temperature exploration platform** for a single location, built on 70–80 years of hourly data. It derives daily average, minimum, and maximum temperature metrics, and organizes visual analysis into five separate tabs:

1. flexible warming charts across different scales
2. seasonal onset shift detection
3. extreme heat and cool analysis
4. variability change exploration
5. cyclicality and recurring pattern exploration

The core value of the platform is helping users visually understand how thermal behavior has changed over time, how thresholds and seasons are shifting, whether extremes are becoming more frequent, and whether long-term warming coexists with recurring patterns.

---

In the next step, I can turn this into a **clean product requirements document format** with sections like **Objective, Scope, User Stories, Functional Requirements, and Non-Functional Requirements**.
