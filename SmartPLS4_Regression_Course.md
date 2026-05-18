# Complete Course: Regression Analysis Using SmartPLS 4
### Based on: Margalina, Kreienbaum, Hair, Becker & Ringle (2026)
### *Journal of Marketing Analytics* — Official Software Tutorial by the SmartPLS Creators

---

> **Who is this course for?**
> Researchers, postgraduate students, and analysts who want to conduct **multiple linear regression** and **logistic regression** using SmartPLS 4 — with correct interpretation, assumption testing, and publication-ready results.
>
> **Prerequisites:** Basic statistics knowledge (mean, variance, correlation). No programming required.

---

## COURSE OVERVIEW

| Module | Title | Type |
|--------|-------|------|
| 1 | Foundations of Regression Analysis | Theory |
| 2 | The HBAT Case Study & Dataset | Data Setup |
| 3 | SmartPLS 4 Interface & Navigation | Software |
| 4 | The 6-Stage Regression Workflow | Framework |
| 5 | Case Study I — Multiple Linear Regression | Hands-On |
| 6 | Case Study II — Logistic Regression | Hands-On |
| 7 | Interpreting & Reporting Results | Output |
| 8 | Advanced Extensions in SmartPLS | Advanced |
| 9 | Common Mistakes & How to Fix Them | Applied |
| 10 | Practice Exercises & Self-Assessment | Assessment |

**Estimated time:** 12–16 hours (self-paced)

---

---

# MODULE 1: FOUNDATIONS OF REGRESSION ANALYSIS

## 1.1 What Is Regression Analysis?

Regression analysis is a statistical technique for **examining relationships between a dependent variable and one or more independent variables**. It is used for three core purposes:

| Purpose | Question It Answers |
|---------|-------------------|
| **Explanation** | Which independent variables significantly influence the dependent variable, and how strongly? |
| **Prediction** | Given known values of the independent variables, what is the predicted value of the dependent variable? |
| **Both** | Explain relationships AND predict new outcomes |

> **Key term:** The dependent variable (DV) is also called the *criterion* or *outcome variable*. Independent variables (IVs) are called *predictors* or *regressors*.

---

## 1.2 Multiple Linear Regression (MLR)

### What it is:
A technique that explains a **single metrically measured** dependent variable using **two or more** independent variables.

### The regression equation:
```
Y = β₀ + β₁X₁ + β₂X₂ + ... + βₖXₖ + ε
```

Where:
- **Y** = dependent variable
- **β₀** = intercept (constant) — expected value of Y when all IVs = 0
- **β₁ ... βₖ** = regression coefficients for each IV
- **ε** = error term (residual)

### Types of regression coefficients:

| Type | Name | Interpretation |
|------|------|----------------|
| **Unstandardized** (B) | Raw coefficient | Change in Y for a 1-unit increase in X (keeping other IVs constant) |
| **Standardized** (β) | Beta coefficient | Change in Y (in standard deviations) for a 1 SD increase in X — allows comparison across variables |

> **Rule of thumb:** Use standardized coefficients to compare the *relative importance* of different predictors. The predictor with the **largest absolute β value** is the strongest predictor.

### How OLS estimation works:
SmartPLS uses **Ordinary Least Squares (OLS)** estimation. OLS minimizes the **sum of squared residuals** (SSR):

```
SSR = Σ(yᵢ - ŷᵢ)²
```

Where `yᵢ` = actual value and `ŷᵢ` = predicted value. OLS finds the line that minimizes this total squared vertical distance.

---

## 1.3 Logistic Regression

### What it is:
A regression technique where the **dependent variable is binary** (0 or 1, yes or no, group A or group B).

### Why not just use OLS with a binary DV?
Because predicted values from OLS can fall **outside the 0–1 range** (e.g., a predicted probability of −0.2 or 1.5 is meaningless). Logistic regression uses a **sigmoid (S-shaped) transformation** to keep all predictions between 0 and 1.

### The two-step process:

**Step 1 — Linear model of log-odds (logit):**
```
ln(Odds) = β₀ + β₁X₁ + β₂X₂ + ... + βₚXₚ
```

Where:
```
Odds = P(Y=1) / P(Y=0)   [ratio of probability of outcome 1 to outcome 0]
```

**Step 2 — Convert to probability via sigmoid:**
```
P(Y=1|X) = Odds / (1 + Odds) = e^(β₀ + β₁X₁ + ...) / (1 + e^(β₀ + β₁X₁ + ...))
```

### Interpreting logistic coefficients — THREE ways:

| Output | What it is | How to interpret |
|--------|-----------|-----------------|
| **Log-odds coefficient (β)** | Change in log-odds per 1-unit increase in X | Positive = increases P(Y=1); Negative = decreases P(Y=1) |
| **Odds Ratio (e^β)** | Exponentiated coefficient | > 1 = increases odds; < 1 = decreases odds; = 1 = no effect |
| **% change in odds** | (e^β − 1) × 100% | e.g., e^β = 0.004 → odds decrease by 99.6% |

> **Critical insight:** Logistic coefficients CANNOT be interpreted as direct changes in probability. You must use odds ratios for magnitude, or compute marginal effects separately.

---

## 1.4 MLR vs. Logistic Regression — Side-by-Side Comparison

| Feature | Multiple Linear Regression | Logistic Regression |
|---------|--------------------------|-------------------|
| Dependent variable type | Metric (continuous) | Binary (0/1) |
| Estimation method | OLS | Maximum Likelihood (ML) |
| Output scale | Continuous predicted values | Probability (0–1) |
| Key coefficient | β (unstandardized/standardized) | β (log-odds) + odds ratio |
| Model fit measure | R², Adjusted R², ANOVA F-test | −2LL, Pseudo R², Confusion matrix |
| Significance test | t-test | Wald test |
| Minimum sample size | 15–20 obs per predictor | 400+ recommended (Hosmer & Lemeshow) |
| Normality assumption | Yes (residuals) | No |
| Homoscedasticity | Yes | No |
| Multicollinearity assumption | Yes | Yes |

---

---

# MODULE 2: THE HBAT CASE STUDY & DATASET

## 2.1 About HBAT

HBAT is an actual company that manufactures and sells **paper products**. The dataset (N = 100 observations) is used throughout Hair et al.'s (2019) textbook *Multivariate Data Analysis* and represents real product marketing situations (disguised for confidentiality).

The dataset contains **23 variables** across three categories:

---

## 2.2 Dataset Variables (Full Reference Table)

### Category 1: Data Warehouse Classification Variables (X₁–X₅)

| Variable | Name | Scale | Values |
|----------|------|-------|--------|
| X₁ | Customer Type | 1–3 ordinal | 1 = <1 yr; 2 = 1–5 yrs; 3 = >5 yrs |
| X₂ | Industry Type | Binary | 0 = Magazine; 1 = Newsprint |
| X₃ | Firm Size | Binary | 0 = Small (<500 emp); 1 = Large (500+) |
| **X₄** | **Region** | **Binary** | **0 = USA/North America; 1 = Outside N. America** |
| X₅ | Distribution System | Binary | 0 = Indirect (broker); 1 = Direct |

> **X₄ (Region) is the dependent variable in the Logistic Regression case study.**

---

### Category 2: Perceptions of HBAT (X₆–X₁₈) — All 0–10 scale (0 = Poor, 10 = Excellent)

| Variable | Name | What It Measures |
|----------|------|-----------------|
| X₆ | Product Quality | Perceived level of product quality |
| X₇ | E-Commerce Activities/Website | Image of website and user-friendliness |
| X₈ | Technical Support | Technical support offered |
| X₉ | Complaint Resolution | Timeliness of complaint resolution |
| X₁₀ | Advertising | Advertising campaign perceptions |
| X₁₁ | Product Line | Depth and breadth of product line |
| X₁₂ | Salesforce Image | Overall image of salesforce |
| X₁₃ | Competitive Pricing | Competitive pricing perceptions |
| X₁₄ | Warranty and Claims | Standing behind warranties/claims |
| X₁₅ | New Products | Development of new products |
| X₁₆ | Ordering and Billing | Efficiency of ordering/billing |
| X₁₇ | Price Flexibility | Willingness to negotiate prices |
| X₁₈ | Delivery Speed | Time to deliver after order placed |

> These variables serve as **independent variables in both regression models.**

---

### Category 3: Purchase Outcomes (X₁₉–X₂₃)

| Variable | Name | Scale |
|----------|------|-------|
| **X₁₉** | **Customer Satisfaction** | **0–10 (DV in Multiple Linear Regression)** |
| X₂₀ | Likelihood of Recommending HBAT | 0–10 |
| X₂₁ | Likelihood of Future Purchases | 0–10 |
| X₂₂ | Percentage of Purchases from HBAT | 0–100% |
| X₂₃ | Perception of Future Relationship | Binary |

---

## 2.3 The Two Regression Models

### Multiple Linear Regression Model:

| Role | Variable | Name |
|------|----------|------|
| **Dependent (DV)** | X₁₉ | Customer Satisfaction |
| Independent (IV) | X₆ | Product Quality |
| Independent (IV) | X₇ | E-Commerce Activities |
| Independent (IV) | X₉ | Complaint Resolution |
| Independent (IV) | X₁₁ | Product Line |
| Independent (IV) | X₁₂ | Salesforce Image |

**Observations-to-IVs ratio = 100 ÷ 5 = 20:1** ✅ (meets the minimum of 15–20:1 guideline)

---

### Logistic Regression Model:

| Role | Variable | Name |
|------|----------|------|
| **Dependent (DV)** | X₄ | Region (0 = USA, 1 = Outside N. America) |
| Independent (IVs) | X₆–X₁₈ | All 13 HBAT perception variables |

---

---

# MODULE 3: SmartPLS 4 INTERFACE & NAVIGATION

## 3.1 Key Views in SmartPLS 4

SmartPLS 4 has four main areas you will use:

| View | Where to Find It | What It Does |
|------|-----------------|-------------|
| **Workspace** | Left sidebar | Shows all your Projects, Models, and Data files |
| **Modeling View** | Main canvas | Where you draw/view the regression path diagram |
| **Data View** | Tab at top | Shows your dataset; use Setup to rename variables |
| **Results Report** | Opens after calculation | All outputs: Graphical, Final Results, Quality Criteria, etc. |

---

## 3.2 Importing the Sample Projects

SmartPLS 4 includes built-in HBAT data — you do NOT need to import external files.

**Step-by-step:**
1. Open SmartPLS 4 → go to **Workspace view**
2. Click **"Sample projects"** in the Workspace panel
3. Navigate to **"Regression and NCA sample projects"**
4. Tick the box next to:
   - ✅ **Regression model**
   - ✅ **Logistic regression**
5. Both projects now appear in your Workspace:
   - `Example – Regression model`
   - `Example – Logistic regression`

**Cleaning up (optional but recommended for clarity):**
- In each project, **keep only ONE model** (the Multivariate Data Analysis book model)
- Keep only ONE dataset per project:
  - `HBAT_regression_data [100]` in the Regression project
  - `HBAT_splits_data [100]` in the Logistic regression project
- To delete unwanted models: left-click → right-click → **Delete resource** → Confirm

---

## 3.3 Variable Naming Tip

> The paper authors recommend **renaming variables** (e.g., X1 → X01, X6 → X06) in the SmartPLS Data View → Setup tab. This ensures **ascending alphabetical/numerical order** in all output tables and graphs. Without this, X12 would appear before X6 in outputs.

**How to rename:** Data View → Setup tab → click on a variable name → type new name.

---

---

# MODULE 4: THE 6-STAGE REGRESSION WORKFLOW

Hair et al. (2019) prescribe **6 stages** for conducting proper regression analysis. These apply to BOTH multiple linear and logistic regression (with some differences in Stage 3).

---

## Stage 1: SELECT THE OBJECTIVES

**Key decisions:**
- What is the purpose? → Explanation, Prediction, or Both?
- What is the dependent variable? → Metric (use MLR) or Binary (use Logistic)?
- What are the independent variables?
- Is the model theory-driven or exploratory?

> **Important guidance from Hair et al. (2019):** Always build a **theoretically justified model**. Avoid automated variable selection methods (stepwise, forward, backward) because they are atheoretical and do not account for multicollinearity, outliers, or interpretability. Include every variable that theory suggests is relevant.

---

## Stage 2: RESEARCH DESIGN

**Key decisions:**

### Sample Size Requirements:

| Analysis Type | Guideline | Our Case |
|---------------|-----------|----------|
| MLR | 15–20 observations per IV | 100 obs / 5 IVs = 20:1 ✅ |
| Logistic | 400+ recommended; smaller samples possible | 100 obs (small, acknowledged) |

### Variable Measurement:
- **DV for MLR:** Must be metric (continuous, interval/ratio scale)
- **DV for Logistic:** Must be binary (0/1)
- **IVs for both:** Can be metric OR discrete
  - Discrete IVs need **dummy coding** (0/1) before inclusion
  - In our case study, all IVs are metric (0–10 scale) — no recoding needed

### Data Split for Logistic Regression:
Hair et al. (2019) recommend splitting data into:
- **Estimation sample** (60%) → for building the model
- **Holdout sample** (40%) → for validation

*Note: The tutorial paper uses the full N=100 for illustration purposes (deviating from the textbook to show all results).*

---

## Stage 3: TEST ASSUMPTIONS

This stage differs between MLR and logistic regression:

### MLR Assumptions (Gauss-Markov Theorem):

| # | Assumption | What It Means | How to Test in SmartPLS |
|---|-----------|--------------|------------------------|
| 1 | **Linearity in parameters** | The IVs enter linearly (the relationship between Y and X doesn't need to be linear, but parameters must be) | Predicted vs. Residual plot |
| 2 | **Random sampling** | Data is a random sample from the population | Study design check |
| 3 | **No perfect multicollinearity** | No IV is a perfect linear combination of others | VIF values + Condition Index |
| 4 | **Zero conditional mean (exogeneity)** | Predictors contain no systematic information about the error term | Assumption of study design |
| 5 | **Homoscedasticity** | Constant variance of error term across all IV values | Predicted vs. Residual plot + Breusch-Pagan test |

**Additional checks for MLR:**
- **Normality of residuals:** QQ-plot + Residual histogram
- **Independence of residuals:** Residual autocorrelation plot + Durbin-Watson test

---

### Logistic Regression Assumptions:

| Assumption | Applies? | Note |
|-----------|---------|------|
| No perfect multicollinearity | ✅ Yes | Same check as MLR |
| Independent observations | ✅ Yes | Each respondent is independent |
| Linearity of IVs with **log-odds** (not probability) | ✅ Yes | Box-Tidwell test (not yet in SmartPLS — check manually) |
| Normality of residuals | ❌ No | Does not apply to logistic regression |
| Homoscedasticity | ❌ No | Does not apply to logistic regression |

---

## Stage 4: ESTIMATE THE MODEL & ASSESS FIT

### For MLR:

| Measure | Location in SmartPLS | What to Look For |
|---------|---------------------|-----------------|
| **F-ratio (ANOVA)** | Final Results → Summary ANOVA | p < 0.05 (model is significant overall) |
| **R²** | Quality Criteria → R-square | Higher is better; 0.791 = 79.1% variance explained |
| **Adjusted R²** | Quality Criteria → R-square | Should be close to R² (large gap = overfitting) |
| **Durbin-Watson** | Quality Criteria → R-square | ~2.0 = no autocorrelation; <1.5 or >2.5 = concern |

**Understanding the ANOVA table:**

| Term | Formula | Our Result |
|------|---------|-----------|
| Regression SS | Variance explained by model | 111.205 |
| Error SS | Unexplained variance | 29.422 |
| Total SS | Total variance | 140.628 |
| R² | Regression SS / Total SS | 111.205 / 140.628 = **0.791** |
| Mean Square Regression | Reg SS / # of IVs | 111.205 / 5 = 22.241 |
| Mean Square Error | Error SS / (N – k – 1) | 29.422 / 94 = 0.313 |
| **F-ratio** | MSR / MSE | 22.241 / 0.313 = **71.058** |
| **p-value** | Significance of F | **0.000** ✅ |

---

### For Logistic Regression:

| Measure | Location in SmartPLS | What to Look For |
|---------|---------------------|-----------------|
| **Deviance (−2LL)** | Model Fit → Fit Summary | Lower than null model → better fit |
| **McFadden's R²** | Model Fit → Fit Summary | 0 to 1; higher = better fit |
| **Cox & Snell's R²** | Model Fit → Fit Summary | Higher = better (cannot reach 1.0) |
| **Nagelkerke's R²** | Model Fit → Fit Summary | Modified Cox & Snell — CAN reach 1.0 |
| **AIC / BIC** | Model Fit → Fit Summary | Lower than null model = better fit |
| **Confusion Matrix** | Final Results → Predictions | % correctly classified per group |

**Null model vs. estimated model (our results):**

| | Null Model | Estimated Model |
|--|-----------|----------------|
| Deviance (−2LL) | 133.750 | **30.789** ✅ Much lower |
| Pseudo R² values | — | McFadden's, Cox & Snell's, Nagelkerke's all > 0.5 ✅ |

**Confusion Matrix results:**
| Group | Correct Classification |
|-------|----------------------|
| Group 0 (USA/North America) | **97.436%** |
| Group 1 (Outside N. America) | **91.803%** |

> Both groups classified with >90% accuracy — excellent model performance.

---

## Stage 5: INTERPRET THE VARIATE (REGRESSION COEFFICIENTS)

### For MLR — 3-step interpretation:

**Step 1: Check statistical significance**
- 95% confidence interval does NOT include zero → significant
- Or: p-value < 0.05

**Step 2: Check direction (sign)**
- Positive β → higher X predicts higher Y
- Negative β → higher X predicts lower Y

**Step 3: Assess relative importance**
- Use standardized β coefficients
- Higher |β| = stronger predictor
- Practical relevance threshold: |β| > 0.10

**Our MLR results:**

| Variable | Standardized β | Significant? | Direction |
|----------|---------------|-------------|-----------|
| Salesforce Image (X₁₂) | **0.697** | ✅ Yes | Positive (strongest!) |
| Product Quality (X₆) | 2nd highest | ✅ Yes | Positive |
| Complaint Resolution (X₉) | 3rd | ✅ Yes | Positive |
| E-Commerce (X₇) | 4th | ✅ Yes | **Negative** (counterintuitive — see note) |
| Product Line (X₁₁) | 5th | ✅ Yes | Positive |

> **Note on negative E-Commerce coefficient:** Although initially surprising, Hair et al. (2019) explain this is likely due to multicollinearity or suppressor effects in the multivariate context. It does NOT mean that better e-commerce leads to lower satisfaction in isolation.

---

### For Logistic Regression — 3-step interpretation:

**Step 1: Wald test significance (p < 0.05)**

**Step 2: Direction of logistic coefficient:**
- Negative → decreases P(Y=1) as X increases
- Positive → increases P(Y=1) as X increases

**Step 3: Odds ratio (e^β) for magnitude:**

**Our logistic results:**

| Variable | Logistic β | Odds Ratio (e^β) | Significant? | Interpretation |
|----------|-----------|-----------------|-------------|----------------|
| E-Commerce (X₇) | **−5.489** | **0.004** | ✅ Yes | Odds decrease by **99.6%** per unit increase |
| Advertising (X₁₀) | −1.912 | **0.148** | ✅ Yes | Odds decrease by **85.2%** per unit increase |
| Salesforce Image (X₁₂) | **8.201** | **14.045** | ✅ Yes | Odds **increase by 3,644%** per unit increase |

> **Reading odds ratios:** X₁₂ odds ratio of 14.045 means: for each 1-point increase in Salesforce Image, the odds of the customer being outside North America are multiplied by 14.045 — a massive positive effect.

---

## Stage 6: VALIDATE THE RESULTS

**For MLR:**
- Split sample: use part for estimation, part for holdout validation
- Compare R² of estimation sample vs. holdout sample (similar values = generalizable)
- Check all assumption plots confirm no violations

**For Logistic:**
- Confusion matrix on holdout sample
- Check McFadden's R² is > 0.2 (acceptable fit) or > 0.4 (good fit)
- Values > 0.5 = excellent (our result)

---

---

# MODULE 5: CASE STUDY I — STEP-BY-STEP MULTIPLE LINEAR REGRESSION

## 5.1 Open the Model

1. In SmartPLS Workspace, find **`Example – Regression model`** project
2. **Double-click** on `Multivariate Data Analysis book` model
3. The **Modeling View** opens showing the path diagram with:
   - 1 dependent variable: X₁₉ (Customer Satisfaction)
   - 5 independent variables: X₆, X₇, X₉, X₁₁, X₁₂
   - 1 intercept node

---

## 5.2 Run the Analysis

1. Click **"Calculate"** in the top menu bar
2. Select **"Regression analysis"**
3. A dialog box opens — configure:
   - Test type: **Two-tailed** (default)
   - Significance level: **0.05** (default)
   - Standard error type: **Normal standard errors** (default)
   - ✅ Tick: **"Open report"**
4. Click **"Start calculation"**

---

## 5.3 View Graphical Output

After calculation, the **Results Report** opens automatically at **Graphical output**.

**Customize what is displayed (bottom-left panel):**
- For independent variables → select: **"Standardized coeffs. and p values"**
- For dependent variable → keep: **"R-square"**

**What you see:**
- Arrows from each IV to X₁₉ with **β coefficient + (p-value)** displayed
- X₁₉ node shows **R² = 0.791** (79.1% of variance explained)

---

## 5.4 Check ANOVA Table

Navigate: **Final Results → Summary ANOVA results**

Read:
- Regression SS = 111.205
- Error SS = 29.422
- F-ratio = 71.058
- p = 0.000 → **The overall model is highly significant** ✅

---

## 5.5 Check R² and Adjusted R²

Navigate: **Quality Criteria → R-square**

| Measure | Value | Interpretation |
|---------|-------|---------------|
| R² | **0.791** | 79.1% of variance in Customer Satisfaction explained ✅ |
| Adjusted R² | **0.780** | Very close to R² → no overfitting ✅ |
| Durbin-Watson | Check value | Should be ~2.0 |

---

## 5.6 Examine Coefficients

Navigate: **Final Results → Summary coefficients**

**Reading the output:**
- **Lower bound** and **Upper bound** = 95% confidence interval
- If CI **does not cross zero** → statistically significant
- Check both unstandardized AND standardized columns

**Ranking predictors by importance (standardized β):**
1. Salesforce Image (X₁₂) — highest β → strongest predictor
2. Product Quality (X₆)
3. Complaint Resolution (X₉)
4. E-Commerce (X₇) — negative
5. Product Line (X₁₁)

---

## 5.7 Check Multicollinearity

Navigate: **Quality Criteria → Collinearity statistics**

| Diagnostic | Threshold | What Happens If Exceeded |
|-----------|-----------|------------------------|
| **VIF** (Variance Inflation Factor) | < 3 (conservative) or < 5 (liberal) | Coefficients are unreliable |
| **Condition Index** | < 30 | Higher values suggest multicollinearity |

**Our results:** All VIF < 3 ✅, All Condition Index < 30 ✅ → Multicollinearity is NOT a concern.

> **What is VIF?** VIF = 1/(1−R²ⱼ) where R²ⱼ is the R² from regressing Xⱼ on all other IVs. VIF of 3 means Xⱼ shares 67% variance with other IVs.

---

## 5.8 Test Assumptions — Graphical Diagnostics

### Assumption 1: Linearity + Homoscedasticity
Navigate: **Quality Criteria → Predicted value → Predicted vs. residual**

**What to look for:**
- ✅ **Pass:** Random scatter, no pattern, roughly constant spread
- ❌ **Fail (non-linearity):** Curved/U-shaped pattern
- ❌ **Fail (heteroscedasticity):** Fan-shaped pattern (spread increasing or decreasing)

**Our result:** No pattern → Linearity ✅, Homoscedasticity ✅

---

### Assumption 2: Predicted vs. Actual Values
Navigate: **Quality Criteria → Predicted value → Predicted vs. actual**

**What to look for:**
- ✅ **Pass:** Points approximately on a diagonal line, no systematic curve
- ❌ **Fail:** Systematic non-linear curve

**Our result:** No curve → ✅

---

### Assumption 3: Homoscedasticity (Formal Test)
Navigate: **Quality Criteria → Breusch-Pagan test**

| Result | Interpretation |
|--------|---------------|
| p > 0.05 | Homoscedasticity confirmed ✅ |
| p ≤ 0.05 | Heteroscedasticity detected → use robust standard errors |

**Our result:** p > 0.05 → Homoscedasticity ✅

---

### Assumption 4: Independence of Residuals
Navigate: **Quality Criteria → Residuals → Residual autocorrelation plot**

**Also check the Durbin-Watson statistic (in R-square results):**

| Durbin-Watson | Interpretation |
|--------------|---------------|
| ~2.0 | Independence confirmed ✅ |
| < 1.5 | Positive autocorrelation (concern) |
| > 2.5 | Negative autocorrelation (concern) |

**Our result:** No pattern in autocorrelation plot + DW ≈ 2.0 → Independence ✅

---

### Assumption 5: Normality of Residuals
Navigate: **Quality Criteria → Residuals → QQ plot** AND **Residual histogram**

**QQ plot:** Points should fall approximately on the diagonal reference line
**Histogram:** Residuals should be approximately bell-shaped

**Our result:** Most residuals follow normal distribution (a few deviations at tails — normal for real data) ✅

---

---

# MODULE 6: CASE STUDY II — STEP-BY-STEP LOGISTIC REGRESSION

## 6.1 Open the Logistic Regression Model

1. In Workspace, find **`Example – Logistic regression`** project
2. **Double-click** on `Multivariate Data Analysis book` model
3. Modeling View shows:
   - Binary DV: **X₄ (Region)**
   - 13 IVs: X₆ through X₁₈ (all HBAT perception variables)

**Optional variable display fix:**
- Double-click on X₄ → **Indicator sort order** → select **"Import order"**
- This shows IVs in the same order as in Fig. 18 of the paper

---

## 6.2 Run Logistic Regression

1. Click **"Calculate"** in menu bar
2. Select **"Logistic regression"**
3. Dialog box opens — configure:
   - Test type: **Two-tailed** (default)
   - Significance level: **0.05** (default)
   - Maximum iterations: keep default
   - Stopping criterion: keep default
   - ✅ Tick **"Open report"**
4. Click **"Start calculation"**

---

## 6.3 Assess Overall Model Fit

Navigate: **Model fit → Fit summary**

**Primary criterion — Deviance (−2LL):**

| Model | Deviance (−2LL) | Better? |
|-------|----------------|---------|
| Null model (intercept only) | 133.750 | Baseline |
| **Estimated model** | **30.789** | ✅ Much lower → better fit |

**Pseudo R² measures (all > 0.5 in our case → excellent):**

| Measure | Value | Threshold |
|---------|-------|-----------|
| McFadden's R² | > 0.5 | > 0.2 = acceptable; > 0.4 = good |
| Cox & Snell's R² | > 0.5 | Higher = better (max < 1.0) |
| Nagelkerke's R² | > 0.5 | Higher = better (can reach 1.0) |

**AIC and BIC:** Both lower than null model → ✅ Estimated model is better

---

## 6.4 Check Confusion Matrix

Navigate: **Final Results → Predictions and probabilities → Confusion matrix**

| | Predicted: 0 (USA) | Predicted: 1 (Non-USA) | Correct % |
|--|-------------------|----------------------|-----------|
| **Actual: 0 (USA)** | ✓ | × | **97.436%** |
| **Actual: 1 (Non-USA)** | × | ✓ | **91.803%** |

> Both groups classified with exceptional accuracy. The model creates strong separation between the two groups.

---

## 6.5 Examine Logistic Coefficients

Navigate: **Final Results → Coefficients**

**Significance:** Wald test statistic — significant if p < 0.05

**Three significant predictors:**

| IV | β (log-odds) | Wald | Sig? | e^β (Odds Ratio) | % Change in Odds |
|----|-------------|------|------|-----------------|-----------------|
| X₇ (E-Commerce) | −5.489 | high | ✅ | **0.004** | **−99.6%** |
| X₁₀ (Advertising) | −1.912 | high | ✅ | **0.148** | **−85.2%** |
| X₁₂ (Salesforce Image) | +8.201 | high | ✅ | **14.045** | **+3,644%** |

**Interpretation of significant coefficients:**

1. **X₇ (E-Commerce, β = −5.489):** Higher e-commerce ratings → **lower** probability of being outside N. America (coded as 1). The odds of being outside N. America decrease by 99.6% for each 1-point increase.

2. **X₁₀ (Advertising, β = −1.912):** Higher advertising perception → **lower** probability of being outside N. America. Odds decrease by 85.2% per unit.

3. **X₁₂ (Salesforce Image, β = +8.201):** Higher salesforce image rating → **higher** probability of being outside N. America. Odds increase by 3,644% per unit — an extremely strong positive effect.

> **Caution with large effects:** Very large or very small odds ratios (like 0.004 or 14.045) can indicate **quasi-complete separation** — where one variable nearly perfectly predicts group membership. This can be a statistical issue in small samples.

---

---

# MODULE 7: INTERPRETING & REPORTING RESULTS

## 7.1 How to Report MLR Results (Publication Style)

### Reporting the overall model:
> "A multiple linear regression was conducted to examine the predictors of customer satisfaction (X₁₉). The overall model was statistically significant, F(5, 94) = 71.058, p < .001, explaining 79.1% of the variance in customer satisfaction (R² = .791, Adjusted R² = .780)."

### Reporting coefficients:
> "Salesforce image (X₁₂) was the strongest predictor (β = 0.697, p < .05), followed by product quality (X₆, p < .05), complaint resolution (X₉, p < .05), product line (X₁₁, p < .05), and e-commerce activities (X₇, β = negative, p < .05). All VIF values were below 3, indicating no multicollinearity concerns."

### Reporting assumption checks:
> "Assumption testing indicated no significant violations: the predicted vs. residual plot showed no systematic pattern (linearity and homoscedasticity confirmed); the Breusch-Pagan test was non-significant (p > .05); the Durbin-Watson statistic was approximately 2.0 (residual independence confirmed); and the QQ-plot and histogram confirmed approximate normality of residuals."

---

## 7.2 How to Report Logistic Regression Results (Publication Style)

### Reporting model fit:
> "A binary logistic regression was conducted to predict customer region (0 = USA, 1 = Outside N. America). The estimated model demonstrated good fit (Deviance = 30.789) compared to the null model (Deviance = 133.750). Pseudo R² values were all above 0.5 (McFadden's R² > 0.5, Cox & Snell's R² > 0.5, Nagelkerke's R² > 0.5), indicating strong explanatory power."

### Reporting predictive accuracy:
> "The confusion matrix revealed correct classification rates of 97.4% for Group 0 (USA) and 91.8% for Group 1 (Outside N. America), indicating excellent predictive accuracy."

### Reporting significant predictors:
> "Three predictors were statistically significant (Wald test, p < .05): E-commerce activities (X₇, β = −5.489, OR = 0.004), advertising (X₁₀, β = −1.912, OR = 0.148), and salesforce image (X₁₂, β = 8.201, OR = 14.045). Specifically, a one-unit increase in salesforce image perception was associated with a 3,644% increase in the odds of being located outside North America."

---

## 7.3 Common Output Table Format

### Table A: Multiple Linear Regression Results

| Variable | B (Unstd.) | SE | β (Std.) | t | p | 95% CI |
|----------|-----------|-----|---------|---|---|--------|
| Intercept | − | − | − | − | − | − |
| Product Quality (X₆) | | | | | | |
| E-Commerce (X₇) | | | | | | |
| Complaint Res. (X₉) | | | | | | |
| Product Line (X₁₁) | | | | | | |
| Salesforce Image (X₁₂) | | | | | | |
| **R² = .791; Adj. R² = .780; F(5,94) = 71.058, p < .001** |

### Table B: Logistic Regression Results

| Variable | β | SE | Wald | p | Odds Ratio | 95% CI |
|----------|--|-----|------|---|-----------|--------|
| X₇ E-Commerce | −5.489 | | | < .05 | 0.004 | |
| X₁₀ Advertising | −1.912 | | | < .05 | 0.148 | |
| X₁₂ Salesforce | 8.201 | | | < .05 | 14.045 | |
| **−2LL = 30.789; McFadden's R² > 0.5** |

---

---

# MODULE 8: ADVANCED EXTENSIONS IN SmartPLS 4

## 8.1 Necessary Condition Analysis (NCA)

NCA examines whether a variable is a **necessary condition** for an outcome — that is, a minimum level of X that must be present for Y to occur. This complements regression analysis which shows sufficient conditions.

**In SmartPLS:** Calculate → NCA

---

## 8.2 Mediation and Moderation Analysis

SmartPLS supports:
- **Simple mediation:** X → M → Y
- **Moderation:** X × W → Y (add interaction term)
- **Moderated mediation:** Combined
- **PROCESS analysis** (Hayes 2022): Full conditional process analysis within SmartPLS

**How to add moderation:** Create an interaction term in the model builder by connecting the moderator variable with an arrow to the focal path.

---

## 8.3 Importance-Performance Map Analysis (IPMA)

IPMA combines:
- **Importance** (from regression coefficients — which IVs matter most)
- **Performance** (actual mean scores of each IV)

This produces a 2×2 map identifying:
- High importance, low performance → **Priority for improvement**
- High importance, high performance → **Maintain**
- Low importance → **Lower priority**

**In SmartPLS:** Available directly from regression results.

---

## 8.4 Addressing Endogeneity — Gaussian Copula Approach

**What is endogeneity?** When an IV is correlated with the error term, OLS coefficients are biased.

**Solution in SmartPLS:** The **Gaussian Copula approach** (Park & Gupta 2012; Liengaard et al. 2025) — an instrument-variable-free method.

**How to use:** SmartPLS fully implements this. After estimation, go to advanced settings to apply copula corrections.

---

## 8.5 Unobserved Heterogeneity — FIMIX-PLS

**What is it?** When your sample actually consists of different subgroups (segments) with different regression patterns.

**Solution:** FIMIX-PLS (Finite Mixture PLS) identifies latent segments where relationships differ. If segments are found → conduct separate regression per segment.

**In SmartPLS:** Available under the segmentation tools for single-item constructs and regression models.

---

## 8.6 PLS-SEM, CB-SEM, and GSCA

Once you master regression in SmartPLS, you can advance to:

| Method | When to Use |
|--------|------------|
| **PLS-SEM** | Latent variable models with reflective/formative constructs; exploratory |
| **CB-SEM** | Confirmatory factor analysis; established theory testing |
| **GSCA** | Alternative to PLS-SEM with different optimization criteria |

All are accessible within the same SmartPLS 4 interface.

---

---

# MODULE 9: COMMON MISTAKES & HOW TO FIX THEM

## Mistake 1: Using automated variable selection (stepwise/forward/backward)

**Problem:** Atheoretical, ignores multicollinearity, unstable results across samples
**Fix:** Always select variables based on **theory first**. Include all theoretically relevant variables, even if some are not significant.

---

## Mistake 2: Ignoring the difference between unstandardized and standardized coefficients

**Problem:** Comparing unstandardized B values across variables measured on different scales — these are NOT comparable
**Fix:** Always use **standardized β coefficients** to compare relative importance of predictors.

---

## Mistake 3: Using MLR with a binary DV

**Problem:** OLS can predict probabilities outside [0,1] range; violates assumptions
**Fix:** Use **logistic regression** for binary outcomes.

---

## Mistake 4: Ignoring assumption violations

**Problem:** Proceeding with regression despite significant Breusch-Pagan test (heteroscedasticity)
**Fix:** Use **robust standard errors** (White's HC standard errors). Request in SmartPLS settings.

---

## Mistake 5: Interpreting logistic coefficients as probability changes

**Problem:** "A one-unit increase in X₁₂ increases the probability of being outside N. America by 8.201" — WRONG
**Fix:** Logistic β = change in **log-odds**. Use **odds ratio** for interpretation, or compute **marginal effects** if probability change is needed.

---

## Mistake 6: Very small sample with logistic regression

**Problem:** N=100 for logistic regression with 13 predictors is small (recommended: 400+)
**Fix:** Either (a) reduce number of predictors theoretically, (b) collect more data, or (c) clearly acknowledge the limitation in write-up.

---

## Mistake 7: Not checking multicollinearity before interpreting coefficients

**Problem:** High VIF distorts both direction and magnitude of coefficients (can even flip signs)
**Fix:** Always check VIF BEFORE interpreting coefficients. If VIF > 5 for any variable, investigate — consider removing highly correlated IVs.

---

## Mistake 8: Confusing R² and Adjusted R²

**Problem:** Reporting only R² — which always increases when you add more variables, even irrelevant ones
**Fix:** Report **Adjusted R²** as the primary fit measure. If Adjusted R² drops while R² rises, the added variable is useless.

---

## Mistake 9: Treating a significant intercept as meaningful at origin

**Problem:** In our case, the intercept is −1.151 — but all variables are on a 0–10 scale, making a "zero satisfaction" prediction nonsensical
**Fix:** Acknowledge this limitation. The intercept's primary role is to correctly position the regression line, not to be directly interpreted.

---

---

# MODULE 10: PRACTICE EXERCISES & SELF-ASSESSMENT

## Exercise 1: Replication (MLR)

Open SmartPLS 4, import the Regression sample project, and replicate the exact steps in Module 5. Verify you obtain:
- [ ] R² = 0.791
- [ ] F = 71.058, p = 0.000
- [ ] All 5 coefficients significant
- [ ] All VIF < 3
- [ ] Breusch-Pagan p > 0.05

---

## Exercise 2: Replication (Logistic)

Open the Logistic regression sample project and replicate Module 6. Verify:
- [ ] Deviance = 30.789
- [ ] All pseudo R² values > 0.5
- [ ] Confusion matrix: Group 0 = 97.4%, Group 1 = 91.8%
- [ ] Three significant coefficients: X₇, X₁₀, X₁₂

---

## Exercise 3: Alternative DV (MLR)

Use the same HBAT dataset but change the DV to **X₂₀ (Likelihood of Recommending HBAT)** while keeping the same IVs.

Questions:
1. Is the model still significant? What is the new R²?
2. Does salesforce image (X₁₂) remain the strongest predictor?
3. Do any coefficients change direction?
4. Are all assumptions still met?

---

## Exercise 4: Reduced Model (MLR)

Remove **X₇ (E-Commerce)** from the MLR model (the one with the unexpected negative sign).

Questions:
1. Does the R² change substantially?
2. Do the remaining coefficients change noticeably?
3. Does Adjusted R² increase or decrease?
4. What does this tell you about X₇'s role in the model?

---

## Exercise 5: Interpretation Writing Practice

Using the results from Case Study I (MLR), write:
1. A methods paragraph describing how the regression was conducted
2. A results paragraph reporting all key statistics
3. A discussion paragraph interpreting the findings for a paper products company

---

## Self-Assessment Quiz

**Q1.** In OLS regression, what does minimizing the sum of squared residuals mean geometrically?

**Q2.** If a standardized β = 0.50 and another β = −0.30, which variable has stronger relative importance?

**Q3.** A researcher finds R² = 0.85 and Adjusted R² = 0.60. What does this suggest?

**Q4.** In logistic regression, X has a coefficient of −2.3. What is the odds ratio? How do you interpret it?

**Q5.** VIF = 6 for one variable. What is the recommended action?

**Q6.** The Breusch-Pagan test returns p = 0.02. What assumption is violated? What should you do?

**Q7.** You have a binary DV with 80% of cases in category 0. What is the "null model" prediction rate? Why does this matter?

**Q8.** Nagelkerke's R² = 0.62 in your logistic model. How would you interpret this?

---

**Answers:**

1. It finds the line where the sum of squared vertical distances between actual and predicted Y values is as small as possible.
2. β = 0.50 (absolute value 0.50 > 0.30, regardless of sign).
3. Likely overfitting — too many IVs relative to sample size. Adjusted R² penalizes for extra predictors and the large gap (0.25) signals the model may not generalize.
4. Odds ratio = e^(−2.3) ≈ 0.100. Interpretation: each 1-unit increase in X decreases the odds of Y=1 by 90% (OR = 0.10 → odds × 0.10 = 90% reduction).
5. Investigate which variables are collinear. Consider removing one or combining them. VIF > 5 is typically a threshold for concern.
6. Homoscedasticity is violated (heteroscedasticity detected). Use heteroscedasticity-robust standard errors (HC standard errors) in SmartPLS settings.
7. A naive model predicting all cases as category 0 would be correct 80% of the time. If your logistic model achieves similar overall accuracy, it may not be better than just predicting the majority class always.
8. The logistic model accounts for approximately 62% of the variation in the outcome variable — generally considered a good to excellent fit.

---

---

# QUICK REFERENCE CHEAT SHEET

## SmartPLS 4 Regression — Navigation Map

```
IMPORT DATA
└── Workspace → Sample projects → Regression and NCA → tick both projects

MULTIPLE LINEAR REGRESSION
├── Open Model: Workspace → Example-Regression model → double-click model
├── Run: Calculate → Regression analysis → keep defaults → Start calculation
├── Results:
│   ├── Graphical output          → standardized β + p-values + R²
│   ├── Final Results → ANOVA     → F-ratio, p-value
│   ├── Quality Criteria → R-sq   → R², Adj. R², Durbin-Watson
│   ├── Final Results → Coeff.    → unstd. + std. β, CI, significance
│   ├── Quality Criteria → Collin.→ VIF, Condition Index
│   ├── QC → Predicted vs Resid.  → linearity + homoscedasticity
│   ├── QC → Predicted vs Actual  → overall linearity
│   ├── QC → Breusch-Pagan        → formal homoscedasticity test
│   ├── QC → Residual autocorrel. → independence of residuals
│   └── QC → QQ plot + Histogram  → normality of residuals

LOGISTIC REGRESSION
├── Open Model: Workspace → Example-Logistic regression → double-click
├── Run: Calculate → Logistic regression → keep defaults → Start calculation
├── Results:
│   ├── Graphical output            → logistic β + pseudo R²
│   ├── Model Fit → Fit Summary     → Deviance(-2LL), pseudo R², AIC, BIC
│   ├── Final Results → Predictions → Confusion matrix
│   └── Final Results → Coefficients→ β, Wald, p, Odds Ratio (e^β)
```

---

## Key Thresholds Quick Reference

| Measure | Threshold | Meaning |
|---------|-----------|---------|
| R² | Higher is better; 0.79 = excellent | % variance explained |
| Adjusted R² | Should be close to R² | Penalized for extra IVs |
| F-ratio p-value | < 0.05 | Overall model significant |
| VIF | < 3 (conservative) or < 5 | No serious multicollinearity |
| Condition Index | < 30 | No serious multicollinearity |
| Durbin-Watson | 1.5 – 2.5 | Residual independence |
| Breusch-Pagan p | > 0.05 | Homoscedasticity met |
| Std. β relevance | > 0.10 | Practical significance |
| Deviance (−2LL) | Lower than null model | Good logistic fit |
| McFadden's R² | > 0.2 acceptable; > 0.4 good | Logistic model fit |
| Odds Ratio | > 1 = positive effect; < 1 = negative | Logistic IV direction + size |

---

## Recommended Reading

| Resource | Content |
|----------|---------|
| **Hair et al. (2019)** — *Multivariate Data Analysis*, 8th ed. | Primary reference for all regression theory in this course |
| **Sarstedt & Mooi (2019)** — *A Concise Guide to Market Research* | OLS, ML estimation, practical guidance |
| **Hayes (2022)** — *Introduction to Mediation, Moderation, and Conditional Process Analysis*, 3rd ed. | PROCESS analysis, mediation, moderation |
| **Hosmer, Lemeshow & Sturdivant (2013)** — *Applied Logistic Regression*, 3rd ed. | Deep logistic regression reference |
| **Margalina et al. (2026)** — *Journal of Marketing Analytics* | This course's primary paper |

---

*Course built from: Margalina, V.-M., Kreienbaum, C., Hair, J.F., Becker, J.-M., & Ringle, C.M. (2026). Multiple linear and logistic regression analysis: a SmartPLS 4 software tutorial. Journal of Marketing Analytics. https://doi.org/10.1057/s41270-026-00466-2*

*Open Access — Creative Commons Attribution 4.0 International License*
