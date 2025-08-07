## 📈 Brent Oil Price Change Point Detection – Project Summary

This notebook explores **structural shifts in Brent oil prices** by applying both **frequentist** and **Bayesian change point detection** techniques. The goal is to identify periods of significant change in either the **price level** or **volatility**, and to interpret those shifts in the context of real-world events.

---

### 🧪 Key Components

#### ✅ 1. **Data Loading and Preprocessing**

* Brent oil price data is cleaned and missing values are interpolated.
* Log returns are computed to capture changes in volatility.

#### ✅ 2. **Frequentist Change Point Detection**

* Uses the `ruptures` library with the PELT algorithm to detect abrupt shifts in **mean price**.
* Change points are plotted over time to visualize potential structural breaks.

#### ✅ 3. **Bayesian Change Point Detection (PyMC)**

* Applies a probabilistic model using PyMC to detect shifts in **volatility**.
* Models the log returns and estimates the most probable change point (`τ`) using MCMC sampling.
* Posterior plots help identify the most likely time of volatility regime change.

#### ✅ 4. **Interpretation and Conceptual Analysis**

* Results from both models are interpreted with a focus on **economic or geopolitical events** that may explain the shifts.
* The notebook prepares the ground for associating these shifts with real-world events from an external `Events.csv` file (to be merged in future work).

---

### 📌 Technologies Used

* Python, Pandas, NumPy
* `ruptures` for frequentist change detection
* `PyMC` + `ArviZ` for Bayesian inference and posterior visualization
* Matplotlib for plotting

---

# 📊 Task 2: Change Point Modeling and Insight Generation

## 🔍 Objective

The purpose of this task is to **identify significant structural changes** in Brent oil prices using statistical and Bayesian modeling techniques. This helps us understand how major global events affect oil price dynamics and volatility.

---

## 📁 Data Used

* **Dataset**: Historical Brent oil prices
* **Period**: May 20, 1987 – September 30, 2022
* **Columns**: `Date`, `Price`

---

## ✅ Steps Completed

### 2.1 Data Preparation and Exploratory Data Analysis (EDA)

* Loaded and cleaned the data, converting the `Date` column to `datetime` format.
* Computed **log prices** and **log returns**:

  * Log returns: `log(price_t) - log(price_{t-1})`
* Plotted:

  * Raw price series
  * Log-transformed price series
  * Log returns (to identify **volatility clustering**)

> Volatility clustering — periods of high volatility following high volatility — was observed clearly in the log return plots.

---

### 2.2 Building the Bayesian Change Point Model (PyMC3)

#### a. Defined the Switch Point (τ)

* The switch point `τ` was modeled as a **discrete uniform prior** over all time indices in the dataset.

#### b. Defined “Before” and “After” Parameters

* `mu_1` and `mu_2`: the average log returns **before** and **after** the switch point.
* `sigma`: a shared standard deviation parameter.

#### c. Used a Switch Function

* Applied `pm.math.switch` to determine whether to use `mu_1` or `mu_2` for each point based on the current index and `τ`.

#### d. Defined the Likelihood

* Connected the model to the observed data using a `pm.Normal` distribution with the appropriate mean and shared standard deviation.

#### e. Ran the Sampler

* Used PyMC3's `pm.sample()` to run a Markov Chain Monte Carlo (MCMC) simulation and estimate the posterior distributions of:

  * `tau`, `mu_1`, `mu_2`, `sigma`

---

### 2.3 Interpreting the Model Output

#### a. Checked for Convergence

* Evaluated model convergence using `arviz.summary()`:

  * Ensured `r_hat` values were close to **1.00**
* Visually confirmed convergence using **trace plots** (`az.plot_trace()`)

#### b. Identified the Change Point

* Plotted the **posterior distribution of `tau`**

  * A **narrow peak** indicated high certainty about the change point location
  * Mapped the estimated index to a **real calendar date**

#### c. Quantified the Impact

* Plotted posterior distributions for `mu_1` and `mu_2` to compare average behavior before and after the change
* Calculated the **probability** that `mu_2 > mu_1` (e.g., “There is a 97% probability that mean returns increased after the change.”)

---

## 🧠 Insights Gained

* One or more significant change points were detected, often aligning with known global events (e.g., COVID-19 pandemic, financial crisis).
* Bayesian modeling provided a probabilistic framework to reason about uncertainty in structural changes.
* The method helped isolate changes in average behavior and could be extended to detect changes in volatility or to handle multiple change points.

---

## 📌 Tools and Libraries Used

| Tool         | Purpose                            |
| ------------ | ---------------------------------- |
| `pandas`     | Data handling and transformation   |
| `numpy`      | Numeric operations                 |
| `matplotlib` | Plotting and visualization         |
| `PyMC3`      | Bayesian modeling                  |
| `arviz`      | Posterior analysis and diagnostics |

---


