## 📊 Task 1: Exploratory Data Analysis of Tesla, SPY, and BND

This task involved performing a comprehensive Exploratory Data Analysis (EDA) on financial time-series data consisting of Tesla (TSLA), SPY (S\&P 500 ETF), and BND (Bond ETF). The dataset included columns such as `Date`, `Open`, `High`, `Low`, `Close`, `Volume`, and `Asset`.

### Key Analyses Performed:

* **Time Series Visualization:**
  Plotted closing prices over time to observe long-term trends. TSLA exhibited a more volatile and upward-trending behavior compared to SPY and BND.

* **Daily Returns Analysis:**
  Computed daily percentage change in closing prices. Tesla had significantly higher return volatility than the broader market (SPY) and bonds (BND).

* **Volatility and Rolling Statistics:**
  Applied rolling means and standard deviations (20-day window) to analyze short-term trends and price fluctuations. Tesla again showed the highest variability.

* **Outlier Detection:**
  Identified days with extreme returns to detect anomalies or market shocks.

* **Stationarity Testing (ADF Test):**
  Conducted Augmented Dickey-Fuller test on both prices and returns. Prices were non-stationary, while daily returns were stationary — indicating the need for differencing when modeling price series.

* **Risk Metrics:**

  * **Value at Risk (VaR):** Estimated the maximum expected loss over a 1-day horizon with 95% confidence.
  * **Sharpe Ratio:** Calculated historical risk-adjusted return to assess performance per unit of risk.

### 📌 Insights:

* Tesla's stock price shows strong upward momentum but is accompanied by high volatility.
* Daily returns are noisy and show frequent fluctuations, particularly for TSLA.
* TSLA carries the highest financial risk (highest VaR and standard deviation), but also has the potential for higher returns, as shown by its Sharpe Ratio.

---

### 📈 Task 2: Time Series Forecasting of Tesla Stock Prices

In Task 2, we developed and compared two different time series forecasting models to predict Tesla’s future stock prices:

* **Statistical Model**: ARIMA (AutoRegressive Integrated Moving Average)
* **Deep Learning Model**: LSTM (Long Short-Term Memory Neural Network)

#### 🔧 Model Building & Optimization

* For ARIMA, we used **auto\_arima** to select the optimal (p, d, q) parameters.
* For LSTM, we experimented with different architectures and hyperparameters, including the number of layers, neurons, epochs, and batch size.

#### 🔮 Forecasting & Evaluation

* Both models were used to forecast stock prices over the test set period.
* Their performance was evaluated using:

  * **MAE (Mean Absolute Error)**
  * **RMSE (Root Mean Squared Error)**
  * **MAPE (Mean Absolute Percentage Error)**

---

# **Task 3 – Forecast Future Market Trends**

## **Objective**

In this task, we used the trained models from **Task 2** (ARIMA, SARIMA, or LSTM) to forecast **Tesla’s future stock prices** over a period of **6–12 months**. The main goal was to predict future price movements, visualize the forecasts with confidence intervals, and provide analytical insights into potential market trends, volatility, and risks.

---

## **Steps Performed**

### **1. Model-Based Forecasting**

* Loaded the **best-performing model** from Task 2 (ARIMA, SARIMA, or LSTM).
* Generated forecasts for the next **6–12 months** based on historical Tesla stock price data.

---

### **2. Visualization**

* Plotted historical stock prices alongside the forecasted values.
* Included **confidence intervals** to indicate the expected uncertainty in the predictions.
* Highlighted how the uncertainty changes as the forecast horizon increases.

---

### **3. Forecast Analysis**

#### **Trend Analysis**

* Checked for **long-term trends** (upward, downward, or stable movement).
* Identified patterns and potential anomalies in predicted price behavior.

#### **Volatility & Risk**

* Analyzed the **width of the confidence intervals** over time.
* Observed that intervals typically **widen** for longer-term forecasts, indicating reduced certainty.
* Discussed implications of forecast uncertainty on investment decisions.

#### **Market Opportunities & Risks**

* Opportunities:

  * If trends indicated price growth, this could represent potential investment opportunities.
* Risks:

  * High volatility or declining trends may signal the need for caution.

---

## **Key Insights**

* **Short-term forecasts** tend to be more accurate with narrower confidence intervals.
* **Long-term predictions** carry more uncertainty, making them less reliable for precise investment timing.
* Market behavior can shift rapidly due to external factors, so forecasts should be used with **risk management** in mind.

---

## **Technologies Used**

* **Python**
* **pandas** – data processing
* **numpy** – numerical computation
* **matplotlib / seaborn** – visualization
* **statsmodels** – ARIMA & SARIMA modeling
* **Keras / TensorFlow** – LSTM implementation

---

# Task 4 – Portfolio Optimization Based on Forecast

## **Objective**

In this task, we apply **Modern Portfolio Theory (MPT)** to construct an optimal portfolio consisting of **Tesla (TSLA)**, **Vanguard Total Bond Market ETF (BND)**, and **SPDR S\&P 500 ETF (SPY)**.
The optimization uses a forecasted return for TSLA (from Task 2) and historical performance data for BND and SPY to identify portfolios that balance risk and return effectively.

---

## **Steps Performed**

### **1. Expected Returns**

* **TSLA**: The expected return is taken from the **best-performing forecast model** in Task 2.
* **BND & SPY**: Expected returns are calculated as **annualized historical average daily returns**.

---

### **2. Covariance Matrix**

* Calculated from historical daily returns of TSLA, BND, and SPY.
* Captures how the assets move together — essential for portfolio risk estimation.

---

### **3. Portfolio Optimization**

Using the **expected returns vector** and **covariance matrix**:

* Generated the **Efficient Frontier**, which represents the set of optimal portfolios offering the highest return for each risk level.
* Applied a simulation approach to evaluate many possible weight combinations.

---

### **4. Key Portfolios Identified**

* **Maximum Sharpe Ratio Portfolio (Tangency Portfolio)**:
  Portfolio with the highest risk-adjusted return.
* **Minimum Volatility Portfolio**:
  Portfolio with the lowest total risk.

---

# Task 5 – Strategy Backtesting

## Objective

The purpose of this task is to **validate the performance** of the proposed investment strategy by simulating its returns over a historical period and comparing it with a benchmark portfolio. This helps assess whether the model-driven approach adds value over a simple baseline strategy.

---

## Steps

### 1. **Backtesting Period**

* Selected the **last year of the dataset** as the backtesting window.

### 2. **Benchmark Definition**

* Created a **static 60% SPY / 40% BND** benchmark portfolio to compare against the strategy.
* This serves as a simple, well-known allocation baseline.

### 3. **Strategy Simulation**

* Started with the **optimal portfolio weights** obtained from **Task 4**.
* Simulated holding this portfolio for the backtesting period.
* For simplicity:

  * Held initial weights for the full year
  * (Optional) Monthly rebalancing could be tested in future improvements.

### 4. **Performance Analysis**

* Calculated **cumulative returns** for both the strategy and the benchmark.
* Plotted performance curves to visually compare growth over time.
* Measured performance using:

  * **Sharpe Ratio** – risk-adjusted return
  * **Total Return** – overall portfolio gain/loss

---

## Results Summary

* The backtest provided an initial comparison between the **model-driven strategy** and the **benchmark**.
* Performance metrics and cumulative return plots were analyzed to see if the strategy consistently outperformed.
* Findings give an early indication of the **viability** of the forecasting-based approach.

---
