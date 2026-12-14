# UltraWeb

**UltraWeb** is a zero-dependency, single-file exploratory data science and statistical analysis web application (`UltraWeb.html`). It runs locally in the browser with no external CDNs or backend servers required, persisting ingested datasets and workspace preferences directly in the browser via **IndexedDB** and **`localStorage`**.

---

![UltraWeb](https://raw.githubusercontent.com/mdbench/UltraWeb/master/demo.png)

---

## Core Functionality

### 1. Chunked CSV Ingestion & IndexedDB Dataset Registry
* **Chunked Streaming Parser:** Reads CSV files in 256 KB slices with quoted-field and line-ending handling so large files parse without freezing the UI.
* **Batched IndexedDB Persistence:** Writes records in 2,500-row batches into dedicated IndexedDB stores and tracks dataset metadata in `UltraWebMetaDB`.
* **Live Progress Telemetry:** Displays real-time progress bars, batch/chunk counters, row counts, and completion percentages during ingestion.
* **Dataset Management:** Name custom dataset stores, load a built-in sample dataset (`survey_policy_study`), switch between active datasets from the header or sidebar, and delete stored datasets.

### 2. KPI Summary & Variable Profiler
* **KPI Strip:** Summarizes the active dataset name and ingestion timestamp, total vs. filtered record counts, total columns (numeric vs. categorical split), and data completeness percentage (missing/empty cell count).
* **Descriptive Statistics Profiler:**
  * **Numeric columns:** Computes mean, median, minimum, maximum, population standard deviation ($\sigma$), distinct value count, and valid $N$, classifying columns as binary, discrete, or continuous ($\ge 10$ distinct values).
  * **Categorical/label columns:** Reports unique label count, most frequent label and its count, and non-empty observation count.

### 3. Bivariate Correlation & Scatter Explorer
* **Correlation Metrics:** Calculates Pearson correlation coefficient ($r$), coefficient of determination ($R^2$), sample size ($N$), and qualitative strength/direction across any two numeric columns.
* **SVG Scatter & Trendline Plot:** Renders observations and a dashed ordinary least-squares (OLS) trendline in an inline SVG chart that updates automatically when dataset filters change.

### 4. Dataset Inspector, Multi-Column Filtering & CSV Export
* **Multi-Faceted Filtering:** Combines a global keyword search across all columns with individual per-column filter inputs and a one-click filter reset.
* **Tabular Preview & Export:** Displays matching records in a scrollable table and exports the currently filtered dataset as a `.csv` file.

### 5. Variable Transformation Suite (Labels to Numbers)
* **Interactive Label Mapping:** Lists every distinct value/label in a chosen source column along with row counts and editable numeric code inputs.
* **Quick Mapping Presets:** Includes one-click presets for tripolar sentiment/stance scales (`Agree` / `Neutral` / `Disagree` $\rightarrow$ `1`, `0`, `-1`), ordinal sequences (`1`, `2`, `3`, $\dots$), and binary encoding (`1` / `0`).
* **Transformation Progress Loader:** Shows a dedicated progress bar tracking row-by-row encoding and batched IndexedDB commit progress before adding the new numeric column to the active dataset.

### 6. Multivariate Regression Engine ($X \rightarrow Y_1, Y_2, \dots$)
* **Multi-Outcome Selection:** Select one predictor variable $X$ and one or more numerical outcome variables $Y$ via a checklist (`Select All` and `Clear` controls included).
* **Configurable Confidence Intervals:** Manual percentage input (defaulting to **95%**, supporting custom levels from `50%` to `99.99%`) used for parameter intervals and plotted confidence bands.
* **Linear Regression (OLS):** Enforces a continuous numeric predictor $X$ ($\ge 10$ distinct values) and reports slope ($\beta_1$), standard error $\text{SE}(\beta_1)$, confidence interval, $t$-statistic, two-tailed $p$-value (with significance badge), intercept ($\beta_0$), $R^2$, Pearson $r$, RMSE, and $N$ for each selected $Y$.
* **Logistic Regression (MLE):** Enforces a binary numeric predictor $X$ (2 distinct values) and reports log-odds ($\beta_1$), standard error, confidence interval, odds ratio ($e^{\beta_1}$) with confidence interval, Wald $z$-statistic, two-tailed $p$-value, intercept ($\beta_0$), classification accuracy, log-loss, and $N$ for each selected $Y$.
* **Multi-Series Visualization with Confidence Bands:** Plots fitted curves/lines, shaded confidence bands, and data points across multiple $Y$ outcomes in a single SVG view.

### 7. Theme Support
* **Light & Dark Modes:** Toggle between a light theme (whites, blues, and beiges) and a dark theme (charcoal, black, blues, and warm beige accents), saved automatically in `localStorage`.


## Why is it called UltraWeb?
In WWII, Alan Turing was assigned to a covert British military intelligence program called Ultra. They conducted signals intelligence with the primary purpose of sifting the signal from the noise to crack German military communications.

## Why do we need it?
Browsers have become state of the art applications. Many apps available on app stores can be made with wider compatibility for fractions of the code-base and energy. Cybersecurity is getting harder and harder to achieve and an offline web app makes hacking virtually impossible, a breath of fresh air in a time of insecurity.

## Due-Outs
- Add cloud sync capability

## Want to contribute?
Send me a pull request.