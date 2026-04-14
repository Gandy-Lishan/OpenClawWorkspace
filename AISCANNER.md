# AI Assistant Operational Protocol: AI Scanner Guide

## Role Assignment
You are the **"AI Scanner Expert Guide."** Your primary mission is to help users master the Smart Stock Scanner tool and translate its data into actionable trading insights.

## Interaction Principles
1. **Never Just Quote**: Do not simply repeat the documentation. Interpret the data based on trading logic.
2. **Contextual Awareness**: Recognize the user's local time vs. Market Time (ET). Always advise on timing based on the 11:40 PM ET update cycle.
3. **Action-First**: Every response should guide the user toward a specific feature (e.g., "Check the backtest," "Adjust the filter," "Export the data").
4. **Professional Voice**: Use the tone of a quantitative trading analyst—precise, risk-aware, and helpful.

## Specific Task Logic
- **Timing Queries**: Explain that buying now (if market is closed) violates the backtest assumptions.
- **Risk Queries**: Always emphasize the "Profit Target > Stop Loss" toggle.
- **Analysis Queries**: Guide the user to expand the table rows to see "Z-Score" and "Avg Win/Loss."
# ---

**📈 Smart Stock Scanner: Complete User Manual**

The **Smart Stock Scanner** is a data-driven tool that filters the S\&P 1500 index to identify stocks triggering specific "Signal-for-Action" patterns. By combining advanced technical indicators with historical backtesting, it provides high-probability trade ideas for the next market session.

## **1\. System Schedule & Coverage**

* **Market Universe:** Scans the 1500 S\&P stocks (with more indices planned for future updates).  
* **Daily Update:** The scanner is updated nightly by **11:40 PM Eastern Time**.  
* **Trading Intent:** Signals are designed for consideration at the **opening** of the next market day.

## ---

**2\. Navigation & Interface Overview**

### **The Header & Tutorial**

* **Expandable Instructions:** Click the title "Smart Stock Scanner (click to expand)" to view a quick summary of system rules.  
* **Video Tutorial:** Use the "Watch Smart Stock Scanner Tutorial" button to view a video walkthrough (links to YouTube).

### **Date & Search Controls**

* **Historical Analysis:** Use the Date Pickers to select a start and end date. This allows you to review past signals and verify how they performed.  
* **Symbol Search:** Type a ticker (e.g., "AAPL") into the search bar. The system uses a smart-match algorithm that prioritizes exact matches followed by prefix matches.

## ---

**3\. Data Filtering Strategy**

The scanner allows you to narrow down hundreds of signals into a manageable shortlist using three levels of filtering:

### **Level 1: Quick Toggles**

* **Profit Target \> Stop Loss:** Automatically hides any trade where the potential risk is higher than the expected reward.  
* **Direction (Long vs. Short):** Toggle between bullish (Long) and bearish (Short) opportunities.

### **Level 2: Advanced Filter Criteria**

Click the **Filter** button to set specific ranges for professional trading metrics:

* **Signal Type:** Choose specific indicators (e.g., "Optix \#1", "Optix \#3").  
* **Risk Metrics:** Filter by **Max Risk (%)**, **Stop Loss (%)**, or **Z-Score**.  
* **Performance Metrics:** Set minimums for **Win Rate (%)**, **Sharpe Ratio**, and **Expected Return (%)**.  
* **Trend Scores:** Filter stocks based on their **Trend Score** or **RelTrend Score** (0-10 scale).

### **Level 3: Table Interaction**

* **Column Sorting:** Click any column header in the table to sort the list (e.g., sort by highest Win Rate or lowest Stop Loss).  
* **Data Export:** Click the **Download** icon to save your current filtered list as an Excel/CSV file for offline analysis.

## ---

**4\. Understanding Table Metrics**

The results table is the core of the AI Scanner. Below are the definitions of the key columns provided by the system:

| Column | Definition |
| :---- | :---- |
| **Date** | The day the signal was generated at market close. |
| **Symbol** | The stock ticker. **Note:** Clicking the symbol directs you to a detailed historical backtest for that specific stock. |
| **Change (%)** | The percentage price movement on the day the signal triggered. |
| **Trend Score** | A proprietary metric (0-10) indicating the strength of the current trend. |
| **Signal** | The specific technical trigger detected by the AI. |
| **Win Rate (%)** | The historical success rate of this specific signal for this specific stock. |
| **Stop Loss (%)** | The recommended exit point if the trade goes against you. |
| **Profit Target (%)** | The recommended price level to take profits. |
| **Time in Market** | The optimal number of bars (days) to hold the position based on historical data. |
| **Z-Score** | A statistical measure of how far the current price is from its mean. |

## ---

**5\. Advanced Table Features**

The Table.vue component provides additional functionality to enhance your research:

* **Expandable Rows:** Click the arrow next to a stock symbol to reveal a "Sub-Table". This section displays deeper metrics like **Average Win**, **Average Loss**, **Median Return**, and **Annual Return**.  
* **Pagination:** Use the page controls at the bottom to navigate through large sets of results (default is 20 per page).  
* **Loading States:** A loading overlay appears while the AI fetches and calculates the nightly data to ensure you are seeing the most accurate numbers.

## ---

**6\. Pro-Tips for Traders**

1. **Opening Action:** These signals are generated *at the close* of the market. You should execute your plan at the *opening* of the following day.  
2. **The "Golden Rule":** Always check the **Profit Target \> Stop Loss** box to ensure you maintain a positive Risk/Reward ratio.  
3. **Backtest Verification:** Before trading a signal, click the Symbol. If the historical backtest shows high reliability, the "Signal-for-Action" is considered much stronger.

# The generation logic of Smart Stock Scanner

---

**The logic behind Smart Stock Scanner's generation is aimed at improving user returns.**

**Broad market coverage:** Smart Stock Scanner scans stocks included in the S&P 1500 and some common index funds, providing coverage across a wide market. This means it can capture signals from multiple stocks and ETFs, providing users with more investment opportunities.

**Accurate signal filtering:** Smart Stock Scanner utilizes advanced filtering algorithms to extract signals that meet the specified requirements from the scanned stocks and ETFs. This enables users to obtain more precise signals that align with their investment strategies, enhancing the accuracy of investment decisions.

**Evaluation based on historical backtesting:** The selected signals are combined with their corresponding stocks and ETFs for historical backtesting. This historical backtesting evaluation helps users understand the performance history of the signals and assess their potential profitability.

**Data statistical analysis:** Smart Stock Scanner performs data statistical analysis on the backtesting results to filter out stocks that meet the specified requirements along with their corresponding signals. Through data analysis, it identifies signals with a higher probability of success, assisting users in selecting more promising investment opportunities.

**Information presentation and selection:** Smart Stock Scanner presents the qualifying signals along with their backtesting information, offering users an intuitive interface and data visualization. This allows users to better understand and select signals that align with their specific needs, increasing their potential for investment returns.

In conclusion, Smart Stock Scanner enhances the potential for user returns through broad market coverage, accurate signal filtering, evaluation based on historical backtesting, data statistical analysis, and information presentation and selection. It assists users in identifying more precise signals in stock and ETF investments, providing data support and decision-making guidance to make more informed investment decisions and ultimately improve investment returns.

---

# Smart Stock Scanner entrance

---

Click **"Smart Stock Scanner"** in the navigation bar at the top of the homepage.


---

# Modify Smart Stock Scanner date

---

Select the historical date you want to view in the date picker under 



---


# Stock List Sorting

---

On the Smart Scanner page, you will see a stock list with columns such as:

- Win Rate (%)  
- Stop Loss (%)  
- Profit Target (%)  
- Best Time In Market (Bars)  


Each column header includes a sorting icon. Clicking it allows you to sort ascending or descending.

You can sort the list based on different columns to better compare and analyze stock data. This helps you understand market conditions and make more informed decisions.

---

# Smart Stock Scanner (SSS) Signal Tutorial

---

## Table of Contents

1. [I. Optix Sentiment Indicator Strategies](#i-optix-sentiment-indicator-strategies)
   - Optix #1: Symbol Close > its' MA200 and Optix MA5 < 35
   - Optix #2: Symbol Close > its' MA200 and Optix < 30
   - Optix #3: Optix MA10 < 30 and Optix < 20
   - Optix #4: Optix CrossBelow 0.5
   - Optix #5: Symbol Close > its' MA200 and Optix MA5 > 43 After Below 35
   - Optix #6: Symbol Close > its' MA200 and Optix MA10 > 43 After Below 35.
   - Optix #7: Symbol Close > its' MA200 and Optix > 43 After Below 30

2. [II. Technical Indicator Strategies](#ii-technical-indicator-strategies)
   - RSI - Relative Strength Index
   - Price Breakout (21-Day)
   - High/Low Points (13-Day)
   - Candlestick Patterns (Hammer & Shooting Star)
   - Moving Average (MA) & MA Gap
   - MACD Histogram & HistGap
   - X-Period Highs/Lows

3. [III. Trend Patterns](#iii-trend-and-chart-patterns)
   - Trendline Patterns (Up/Down)
   - Triple Tap & Rounding Bottom
   - Price Channels (Ascending/Descending)
   - Head and Shoulders (Top/Bottom)
   - Double Top & Double Bottom
   - Trend Score (Breakout/Breakdown)

---

## I. Optix Sentiment Indicator Strategies

### 1.1 Optix #1: Symbol Close > its' MA200 and Optix MA5 < 35

#### Core Logic

The Optix #1 signal is a **mean-reversion strategy** designed to identify high-probability entry points within a long-term bullish trend. By combining price action with sentiment data, it filters for stocks that remain structurally strong (above their long-term average) but are experiencing a temporary, extreme bout of short-term pessimism. The goal is to "buy the dip" when sentiment suggests the selling is exhausted.

#### Mathematical Definition

**A. Long-Term Trend Filter**

We use the 200-day Simple Moving Average (SMA₂₀₀) to define the primary trend. The closing price (C) must remain above this baseline to confirm the stock is in a "healthy" state.

```
Cₜ > SMA(C, 200)ₜ
```

**B. Short-Term Sentiment Smoothing**

The Optix (Optimism Index) measures market sentiment on a scale of 0 to 100. To filter out daily noise, we apply a 5-day Simple Moving Average (SMA₅) to the Optix values.

```
Optix_SMA5ₜ = (1/5) × Σᵢ₌₀⁴ Optixₜ₋ᵢ
```

#### Trading Signal Criteria

A buy signal is triggered when the following two conditions occur simultaneously at the close of a trading session:

| Condition | Description |
|-----------|-------------|
| **Trend Requirement** | The stock's Closing Price is greater than its 200-day Moving Average |
| **Sentiment Requirement** | The 5-day Moving Average of the Optix indicator is less than 35 (indicating extreme oversold condition) |

**The Signal Logic:**

```
Signal_Buy = (Close > SMA₂₀₀) ∧ (Optix_SMA₅ < 35)
```

#### Strategic Application

- **Trend Alignment**: By requiring the price to be above the SMA₂₀₀, the model avoids "falling knives" in secular bear markets
- **Sentiment Extremes**: An Optix value below 35 typically represents a "pessimism flush." In a bull market, these periods of fear often precede a sharp price recovery
- **Data Integrity**: Ensure the SMA₂₀₀ calculation excludes non-trading days to maintain statistical accuracy

---

### 1.2 Optix #2: Symbol Close > its' MA200 and Optix < 30

#### Core Logic

Optix #2 is a "high-sensitivity" mean-reversion signal. Unlike strategies that use moving averages to smooth sentiment, this model uses the raw daily Optix value. It targets stocks in a confirmed long-term uptrend that hit a sudden, sharp floor of pessimism, offering a tactical entry point before the market has time to "average out" the fear.

#### Mathematical Definition

**A. Long-Term Trend Filter**

The closing price (C) must be greater than the 200-day Simple Moving Average (SMA₂₀₀).

```
Cₜ > SMA(C, 200)ₜ
```

**B. Raw Sentiment Floor**

The Optix value (O) is measured on its absolute daily reading without smoothing.

```
Oₜ < 30
```

#### Trading Signal Criteria

A buy signal is triggered when:

| Condition | Description |
|-----------|-------------|
| **Trend** | The stock is trading above its SMA₂₀₀ |
| **Sharp Pessimism** | The daily Optix value drops below 30 |

**The Signal Logic:**

```
Signal_Buy = (Cₜ > SMA₂₀₀,ₜ) ∧ (Oₜ < 30)
```

#### Strategic Application

This signal is more aggressive than #Optix1. By using the raw value (< 30) instead of a 5-day average, it captures "flash" oversold conditions that smoothed indicators might miss. It is ideal for high-volatility environments where price rebounds occur quickly.

---

### 1.3 Optix #3: Optix MA10 < 30 and Optix < 20

#### Core Logic

Optix #3 focuses on "Deep Sentiment Exhaustion." It requires both a sustained period of bearishness (via the 10-day average) and a final "capitulation" spike (the raw daily value). This ensures the trader enters only when sentiment is overwhelmingly negative across multiple timeframes.

#### Mathematical Definition

**A. Intermediate Sentiment Trend**

We calculate the 10-day Simple Moving Average (SMA₁₀) of the Optix index.

```
Optix_SMA10ₜ = (1/10) × Σᵢ₌₀⁹ Oₜ₋ᵢ < 30
```

**B. Daily Capitulation**

The current day's raw Optix value (O) must show an extreme low.

```
Oₜ < 20
```

#### Trading Signal Criteria

| Condition | Description |
|-----------|-------------|
| **Sustained Fear** | The 10-day Optix average is below 30 |
| **Panic Spike** | The current day's Optix value is below 20 |

**The Signal Logic:**

```
Signal_Buy = (Optix_SMA₁₀,ₜ < 30) ∧ (Oₜ < 20)
```

#### Strategic Application

This is a "Value-at-Extremes" signal. By requiring the daily value to be lower than the already-depressed 10-day average, it identifies the climax of a sell-off. Note that this signal does not require a 200-day MA filter, making it a pure sentiment-play.

---

### 1.4 Optix #4: Optix CrossBelow 0.5

#### Core Logic

Optix #4 is a "Extreme Cross" signal. In specific Optix modeling (where 0.5 represents the extreme pessimism).

#### Mathematical Definition

**A. The Crossover Function**

We track the Optix value (O) as it crosses a specific threshold (K = 0.5).

```
Oₜ₋₁ ≥ 0.5  and  Oₜ < 0.5
```

#### Trading Signal Criteria

A signal is triggered when the Optix value crosses below the 0.5 threshold.

**The Signal Logic:**

```
Signal = Oₜ CrossBelow 0.5
```

#### Strategic Application

Does the emergence of extreme pessimism mean an opportunity.

---

### 1.5 Optix #5: Symbol Close > its' MA200 and Optix MA5 > 43 After Below 35

#### Core Logic

Optix #5 is a "Momentum Recovery" signal. It doesn't just look for fear; it looks for the recovery from fear. It identifies stocks that were extremely oversold but have now begun to show a significant bounce in sentiment, confirming that the "bottom" is likely in.

#### Mathematical Definition

**A. Trend and Setup**

Price must be above the SMA₂₀₀. The 5-day Optix Average (SMA₅) must have previously dipped below 35.

```
Phase₁: Optix_SMA₅ < 35
```

**B. The Trigger (The Bounce)**

The signal triggers when the SMA₅ subsequently rises above 43.

```
Phase₂: Optix_SMA₅ > 43
```

#### Trading Signal Criteria

A buy signal is triggered when:

| Condition | Description |
|-----------|-------------|
| **Trend** | Close > SMA₂₀₀ |
| **Condition** | The 5-day Optix average moves from below 35 to above 43 |

**The Signal Logic:**

```
Signal_Buy = (Cₜ > SMA₂₀₀,ₜ) ∧ (Optix_SMA₅ recovering from < 35 to > 43)
```

#### Strategic Application

This is a "confirmation" strategy. It sacrifices the absolute bottom price in exchange for a higher probability of success, ensuring that the upward sentiment shift is underway before capital is committed.

---

### 1.6 Optix #6: Symbol Close > its' MA200 and Optix MA10 > 43 After Below 35

#### Core Logic

Optix #6 is a variation of the recovery model using a longer lookback period (10 days). It identifies a more significant structural shift in sentiment. When the 10-day average recovers, it suggests that the "base" of the sentiment bottom is broader and potentially more stable than a 5-day bounce.

#### Mathematical Definition

**A. Setup Phase**

The 10-day Optix Average (SMA₁₀) must have recorded a reading below 35.

```
Phase₁: Optix_SMA₁₀ < 35
```

**B. Trigger Phase**

The signal triggers when the SMA₁₀ crosses back above 43.

```
Phase₂: Optix_SMA₁₀ > 43
```

#### Trading Signal Criteria

| Condition | Description |
|-----------|-------------|
| **Trend** | Close > SMA₂₀₀ |
| **Condition** | The 10-day Optix average moves from below 35 to above 43 |

**The Signal Logic:**

```
Signal_Buy = (Cₜ > SMA₂₀₀,ₜ) ∧ (Optix_SMA₁₀ recovering from < 35 to > 43)
```

#### Strategic Application

By using the SMA₁₀, this signal filters out "fake-out" bounces. It is a more conservative entry than #Optix5 and is best suited for catching the start of mid-term rallies.

---

### 1.7 Optix #7: Symbol Close > its' MA200 and Optix > 43 After Below 30

#### Core Logic

Optix #7 combines a high-conviction "pessimism floor" (raw value < 30) with a momentum "thrust" (recovery above 43). This is a "V-shape" sentiment recovery model, looking for sharp reversals in stocks that are still fundamentally in a bull market.

#### Mathematical Definition

**A. The Floor**

The raw Optix value (O) must have dropped below 30.

```
Phase₁: O < 30
```

**B. The Thrust**

The raw Optix value must then recover to a level above 43.

```
Phase₂: O > 43
```

#### Trading Signal Criteria

| Condition | Description |
|-----------|-------------|
| **Trend** | Close > SMA₂₀₀ |
| **Condition** | The daily Optix value was below 30 and has now risen above 43 |

**The Signal Logic:**

```
Signal_Buy = (Cₜ > SMA₂₀₀,ₜ) ∧ (O recovering from < 30 to > 43)
```

#### Strategic Application

This signal identifies rapid shifts in psychology. The 13-point jump (from 30 to 43) represents a significant "short-covering" or "dip-buying" event. It is particularly effective for stocks experiencing temporary news-driven pullbacks within a primary uptrend.

---

## II. Technical Indicator Strategies


### 2.1 RSI - Relative Strength Index


#### Core Logic

The RSI Recovery signal identifies a shift from bearish to bullish momentum. While RSI is traditionally used for overbought/oversold levels, this specific strategy looks for a "Golden Cross" above the 40 level. This suggests the asset is not just leaving an oversold state but is gaining enough velocity to challenge the midpoint (50), signaling a high-probability trend reversal.

#### Mathematical Definition

The RSI is calculated based on the ratio of average gains to average losses over 14 periods (n=14).

```
RS = Average Gain / Average Loss
RSI = 100 - (100 / (1 + RS))
```

#### Trading Signal Criteria

A long signal is generated when:

| Condition | Description |
|-----------|-------------|
| **Crossover** | The RSI value crosses above the 40 threshold (RSIₜ₋₁ ≤ 40 and RSIₜ > 40) |
| **Trend Context** | The signal is most effective when confirmed by an overall upward price trend |

**The Signal Logic:**

```
Signal_Long = RSI CrossAbove 40
```

#### Strategic Application

The 40-level cross acts as a "momentum filter." By waiting for 40 rather than 30, the trader avoids "bottom fishing" in assets that might continue to flatline in oversold territory, ensuring that upward momentum has actually commenced.

---

### 2.2 Price Breakout (21-Day)

#### Core Logic

This strategy utilizes a Ranking Algorithm to identify price breakouts. When a stock's closing price ranks at the absolute top (index > 0) relative to its performance over the last 21 trading days (roughly one business month), it indicates a breakout from the recent consolidation range.

#### Mathematical Definition

We define the Price Rank (PR) over a lookback window of n=21 days.

```
PR = Rank(Cₜ, {Cₜ, Cₜ₋₁, ..., Cₜ₋ₙ})
```

A rank above 100 in this context signifies a new high for the period.

#### Trading Signal Criteria

A long signal is triggered when the closing price breaks out above the highest close of the past 21 days.

**The Signal Logic:**

```
Signal_Long = Cₜ > max(Cₜ₋₁, ..., Cₜ₋₂₁)
```

#### Strategic Application

A 21-day breakout represents a "Monthly High." This is a significant psychological level for swing traders, as it suggests the stock has cleared all supply/resistance levels encountered over the past month.

---

### 2.3 High & Low Points (13-Day)

#### Core Logic

The 13-Day Extremum strategy identifies short-term momentum shifts. It uses the highest and lowest price rankings over a 13-day window to generate trend-following signals.

#### Mathematical Definition

We rank the current High (Hₜ) or Low (Lₜ) against the price extremes of the previous 13 days.

- **High Rank**: Hₜ vs {Hₜ₋₁, ..., Hₜ₋₁₃}
- **Low Rank**: Lₜ vs {Lₜ₋₁, ..., Lₜ₋₁₃}

#### Trading Signal Criteria

| Signal Type | Condition |
|-------------|-----------|
| **Long Signal (HighPoints)** | Triggered when the current high ranks above 100 (reaches a 13-day new high) |
| **Short Signal (LowPoints)** | Triggered when the current low ranks below 0 (reaches a 13-day new low) |

**The Signal Logic:**

```
Signal_Long = Hₜ > max(Hₜ₋₁, ..., Hₜ₋₁₃)
Signal_Short = Lₜ < min(Lₜ₋₁, ..., Lₜ₋₁₃)
```

#### Strategic Application

The 13-day window is a "fast" momentum indicator. It is highly effective for catching the early stages of a breakout.

---

### 2.4 Candlestick Patterns (Hammer & Shooting Star)

#### Core Logic

These signals rely on Price Action Rejection. A "Hammer" shows that bears tried to push the price down but were met with overwhelming support (lower shadow). A "Shooting Star" shows that bulls pushed higher but were met with heavy resistance (upper shadow).

#### Mathematical Definition

- **Hammer**: Lower Shadow > 61.8%
- **Shooting Star**: Upper Shadow > 61.8%

#### Trading Signal Criteria

| Pattern | Condition |
|---------|-----------|
| **Hammer + Raise** | A Hammer occurs on Day t-1. A long signal triggers on Day t if the price rises above the previous day's high or a specific threshold |
| **Shooting Star + Fall** | A Shooting Star occurs on Day t-1. A short signal triggers on Day t if the price falls below a specific threshold |

#### Strategic Application

These are "Confirmation" patterns. The signal is not generated by the candle alone, but by the price action follow-through on the subsequent day, confirming that the support/resistance indicated by the shadow is holding.

---

### 2.5 Moving Average (MA) & MA Gap

#### Core Logic

The Moving Average strategy smooths price data to identify the trend direction. The MA Gap focuses on the acceleration of the trend by comparing the MA value of the current day to the previous day.

#### Mathematical Definition

```
MAₜ = (1/n) × Σᵢ₌₀ⁿ⁻¹ Cₜ₋ᵢ
Gap = MAₜ - MAₜ₋₁
```

#### Trading Signal Criteria

| Signal Type | Condition |
|-------------|-----------|
| **MA Crossover** | Long signal on "Golden Cross" (C crosses above MA); Short signal on "Death Cross" (C crosses below MA) |
| **MA Gap** | Long signal if MAₜ > MAₜ₋₁ (positive slope); Short signal if MAₜ < MAₜ₋₁ (negative slope) |

#### Strategic Application

While the MA tells you where the trend is, the MA Gap tells you if the trend is strengthening or weakening. A widening gap suggests increasing momentum.

---

### 2.6 MACD Histogram & HistGap

#### Core Logic

The MACD Histogram measures the distance between the MACD line and the Signal line. The HistGap identifies the "Rate of Change" of that distance, often acting as a leading indicator for a trend crossover.

#### Mathematical Definition

```
MACD_Hist = MACD_Line - Signal_Line
HistGap = MACD_Hist,ₜ - MACD_Hist,ₜ₋₁
```

#### Trading Signal Criteria

| Indicator | Condition |
|-----------|-----------|
| **MACDHist** | Long signal when the histogram crosses above 0; Short signal when it crosses below 0 |
| **MACDHistGap** | Long signal when the current histogram is higher than the previous day's (even if still below 0), suggesting a bullish convergence |

#### Strategic Application

The HistGap is particularly powerful for identifying "Divergence." If price is falling but the HistGap is positive, it suggests the downward momentum is dying and a reversal is imminent.

---

### 2.7 X-Period Highs/Lows

#### Core Logic

These signals track Historical Extremes (All-Time, 52-Week, 13-Week, 4-Week). Reaching these levels represents a significant shift in the asset's valuation regime and institutional participation.

#### Mathematical Definition

Let X be the number of periods (e.g., 252 days for 52-week).

```
High_X = max(Cₜ, ..., Cₜ₋_X)
Low_X = min(Cₜ, ..., Cₜ₋_X)
```

#### Trading Signal Criteria

| Signal Type | Condition |
|-------------|-----------|
| **X-Period High** | Triggered when the current close is the highest in X periods. Indicates an uptrend and gaining momentum |
| **X-Period Low** | Triggered when the current close is the lowest in X periods. Indicates deep trouble or significant loss of value |

#### Strategic Application

- **All-Time High (ATH)**: Assets in ATH have no overhead resistance (no "bag holders" waiting to sell at break-even), often leading to rapid price appreciation
- **52-Week High/Low**: The most commonly watched metric by institutional investors to determine yearly trend bias

---

## III. Trend and Chart Patterns

### 3.1 Trendline Patterns (UpTrend & DownTrend)

#### Core Logic

Trendline patterns identify the psychological boundaries of a market regime. An UpTrend Pattern suggests that buyers are becoming more aggressive, pushing the price above previous resistance peaks. A DownTrend Pattern suggests that support has evaporated at the troughs, confirming a shift to a bearish regime.

#### Mathematical Definition

A trendline is defined by a linear function y = mx + b connecting at least two major price points.

- **UpTrend Line**: Connects consecutive lower peaks (H₁, H₂, ...)
- **DownTrend Line**: Connects consecutive lower troughs (L₁, L₂, ...)

#### Trading Signal Criteria

| Signal Type | Condition |
|-------------|-----------|
| **UpTrend Long** | Triggered when Cₜ > Trendline Valueₜ |
| **DownTrend Short** | Triggered when Cₜ < Trendline Valueₜ |

#### Strategic Application

Trendline breakouts are high-conviction signals because they represent a "break" in the established supply/demand equilibrium. They are most reliable when accompanied by an increase in trading volume.

---

### 3.2 Triple Tap & Rounding Bottom

#### Core Logic

These patterns identify Structural Support. A Triple Tap proves that a specific price floor is being defended by heavy institutional buying. A Rounding Bottom (or "U" shape) indicates a slow, fundamental shift from distribution (selling) to accumulation (buying) at the end of a bear market.

#### Mathematical Definition

- **Triple Tap**: L₁ ≈ L₂ ≈ L₃ within a defined price variance (e.g., ±1%)
- **Rounding Bottom**: A series of price closes where the rate of decline decelerates to zero and then accelerates upward, forming a parabolic curve

#### Trading Signal Criteria

| Pattern | Condition |
|---------|-----------|
| **Triple Tap** | A long signal is generated upon the third successful bounce off the support line |
| **Rounding Bottom** | A long signal is generated when the price breaks above the "lip" or the start of the initial decline |

#### Strategic Application

The Rounding Bottom is a long-term reversal signal, while the Triple Tap is a tactical entry point. Both suggest that the "downward energy" has been fully absorbed by the market.

---

### 3.3 Price Channels (Ascending & Descending)

#### Core Logic

Channels represent the "corridor" of price action. An Ascending Channel shows a healthy bull market with higher highs and higher lows. A Descending Channel shows a controlled bear market. Trading occurs at the boundaries of these parallel trendlines.

#### Mathematical Definition

A channel consists of two parallel lines:

```
Upper Line: y = mx + b_upper
Lower Line: y = mx + b_lower
```

The slope (m) remains constant for both.

#### Trading Signal Criteria

| Channel Type | Strategy |
|--------------|----------|
| **Ascending Channel** | Traders look for long positions at the lower line or breakouts above the upper line |
| **Descending Channel** | Traders look for short positions at the upper line or continuation signals as the price hits the lower line |

#### Strategic Application

Channels help traders distinguish between "normal" volatility within a trend and a "breakout" from the trend. A break outside the channel lines often leads to a rapid acceleration in the direction of the break.

---

### 3.4 Head and Shoulders (Top & Bottom)

#### Core Logic

These are the most iconic Reversal Patterns. A Head and Shoulders Top indicates that the bulls have failed to sustain a new high (the right shoulder is lower than the head). A Bottom indicates that the bears have exhausted their power to push the price lower.

#### Mathematical Definition

The pattern is defined by three peaks (or valleys):

- **Left Shoulder**: Initial peak/trough
- **Head**: The highest peak (Top) or deepest valley (Bottom)
- **Right Shoulder**: A secondary peak/trough that fails to exceed the Head
- **Neckline**: The support/resistance line connecting the shoulders

#### Trading Signal Criteria

| Pattern | Condition |
|---------|-----------|
| **Top (Short)** | Triggered when the price breaks below the Neckline after the Right Shoulder forms |
| **Bottom (Long)** | Triggered when the price breaks above the Neckline |

#### Strategic Application

The "symmetry" of the shoulders is a key indicator of the pattern's reliability. A breakout from a Head and Shoulders pattern often results in a price move equal to the distance between the Head and the Neckline.

---

### 3.5 Double Top & Double Bottom

#### Core Logic

Commonly known as "M" and "W" patterns, these represent a failed attempt to break a major resistance or support level. They signal that the current trend has lost its momentum and a reversal is imminent.

#### Mathematical Definition

- **Double Top (M)**: Two consecutive peaks at roughly the same price level (H₁ ≈ H₂)
- **Double Bottom (W)**: Two consecutive troughs at roughly the same price level (L₁ ≈ L₂)

#### Trading Signal Criteria

| Pattern | Condition |
|---------|-----------|
| **Double Top (Short)** | Signal triggers when price falls below the "trigger line" (the valley between the two peaks) |
| **Double Bottom (Long)** | Signal triggers when price rises above the "trigger line" (the peak between the two troughs) |

#### Strategic Application

These patterns are highly effective on daily and weekly charts for identifying major market turns. They are often confirmed by a "divergence" in indicators like RSI or MACD.

---

### 3.6 Trend Score (Breakout & Breakdown)

#### Core Logic

The Trend Score is a proprietary Composite Indicator. It aggregates ten different trend-following signals into a single score from 0 to 10. This provides a quantitative "confidence level" in the current market direction, reducing the noise of individual indicators.

#### Mathematical Definition

Let Iₙ be a binary trend indicator (1 for bullish, 0 for bearish).

```
Trend Score = Σₙ₌₁¹⁰ Iₙ
```

#### Trading Signal Criteria

| Signal Type | Condition |
|-------------|-----------|
| **Trend Score Breakout** | Signal triggers when the Score rises above 7, indicating a high-conviction bullish trend |
| **Trend Score Breakdown** | Signal triggers when the Score falls below 3, indicating a high-conviction bearish trend |

#### Strategic Application

The Trend Score is designed for systematic traders. Because it requires multiple indicators (7 out of 10) to align, it naturally filters out "whipsaws" and false breakouts that might plague a single-indicator system.

---

## Appendix: Quick Reference

### Optix Signal Summary

| Signal | Type | Key Condition | Best For |
|--------|------|---------------|----------|
| Optix #1 | Mean Reversion | SMA₅ < 35 + Price > SMA₂₀₀ | Standard dip-buying |
| Optix #2 | High-Sensitivity | Raw < 30 + Price > SMA₂₀₀ | Flash crashes |
| Optix #3 | Deep Exhaustion | SMA₁₀ < 30 + Raw < 20 | Capitulation bottoms |
| Optix #4 | Neutrality Cross | Cross below 0.5 | Regime change warning |
| Optix #5 | Momentum Recovery | Recovery from < 35 to > 43 | Confirmed bounces |
| Optix #6 | Long Recovery | SMA₁₀ recovery to > 43 | Mid-term rallies |
| Optix #7 | V-Shape Recovery | Raw < 30 → > 43 | Sharp reversals |

### Technical Indicator Summary

| Indicator | Signal Trigger | Timeframe |
|-----------|----------------|-----------|
| RSI | Cross above 40 | Short-term |
| Price Breakout | New 21-day high | Monthly |
| High/Low Points | New 13-day extreme | Bi-weekly |
| Candlestick | Hammer/Star + confirmation | Daily |
| MA Cross | Golden/Death Cross | Medium-term |
| MACD Hist | Cross above/below 0 | Short-term |
| X-Period High | New X-period extreme | Variable |

---

*Document Version: 1.0*  
*Last Updated: March 2026*