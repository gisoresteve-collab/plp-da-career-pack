# Data Analyst Interview Preparation

## Part 1: Technical Interview Questions

### 1. What is a LEFT JOIN in SQL, and when would you use it?

A LEFT JOIN returns all records from the left table and matching records from the right table. Where there is no matching record, the columns from the right table contain NULL values.

I would use a LEFT JOIN when I want to retain all records from a primary dataset while checking whether corresponding information exists in another dataset.

For example, in my retail sales and inventory capstone, I used joins to investigate how sales records relate to inventory records and identify sales records without a valid inventory match.

### 2. How do you handle missing data in a dataset?

I first identify the extent and pattern of missing values and investigate why the data is missing.

I then decide on an appropriate treatment based on the data type, business context and importance of the affected records. Possible approaches include removing records when justified, imputing values using suitable statistical measures, or retaining missing values with an appropriate flag.

I also document the treatment and compare the data before and after cleaning to ensure that the process does not introduce misleading results.

### 3. What is the difference between the mean and the median, and when would you use each?

The mean is calculated by adding all observations and dividing by the number of observations. The median is the middle value after sorting the observations.

The mean is useful when data is reasonably balanced and does not contain extreme values. The median is more resistant to outliers and is often more appropriate for highly skewed data.

For example, when analysing transaction amounts with a long right tail, I would consider the median alongside the mean to avoid allowing a few unusually large transactions to distort the summary.

### 4. What does a p-value mean in statistical hypothesis testing?

A p-value measures how likely it would be to observe a result at least as extreme as the one obtained, assuming the null hypothesis is true.

A small p-value, commonly below a significance level of 0.05, provides evidence against the null hypothesis. It does not represent the probability that the null hypothesis is true.

In my PesaPap growth analytics project, I used a statistical test to compare conversion rates between two experiment groups. The reported p-value was 0.01, providing evidence of a statistically significant difference at the 5% significance level.

### 5. How would you investigate a sudden drop in sales?

I would approach the investigation systematically:

1. Validate the data to confirm that the drop is not caused by missing records, duplicate transactions or reporting errors.
2. Compare sales with previous periods, using equivalent dates and considering seasonality.
3. Break down sales by store, product, category, region and sales channel to identify where the decline occurred.
4. Examine transaction volume, average order value, returns and stock availability.
5. Investigate relevant operational or business changes that may explain the decline.
6. Present the findings and recommend evidence-based actions.

I would avoid assuming a cause before examining the evidence.

---

## Part 2: Behavioural Interview Questions — STAR Method

STAR means:

- **Situation:** Explain the context.
- **Task:** Describe what needed to be achieved.
- **Action:** Explain the steps you personally took.
- **Result:** State the outcome.

### 1. Tell me about a time you identified and solved a difficult data problem.

**Situation:** During my retail sales and inventory capstone project, I had two related datasets containing sales and inventory records. Although many product-store combinations existed in both datasets, not all inventory records were valid on the dates of the sales transactions.

**Task:** I needed to investigate the relationship between the two datasets and determine how reliably sales records could be matched to valid inventory records.

**Action:** I used Python and SQL to clean, validate and compare the datasets. I distinguished between product-store combinations that existed in both datasets and inventory records whose validity periods covered the relevant sales dates.

**Result:** I established that the product-store pair matching rate was 94.87%, while date-valid matching was 73.63%. This helped identify a significant reporting and data-quality issue that required further investigation.

### 2. Tell me about a time you used evidence to make an analytical decision.

**Situation:** In my PesaPap Growth Analytics project, I worked with simulated mobile-money transaction data and an A/B experiment involving two user groups.

**Task:** I needed to assess whether the experimental group performed differently from the control group and communicate the findings accurately.

**Action:** I used Python and statistical analysis to calculate conversion rates, compare the experiment groups and conduct a statistical significance test. I also considered the sample sizes and checked the balance of relevant group characteristics.

**Result:** The control group recorded a conversion rate of 10.46%, while the experimental group recorded 13.81%, representing a 31.96% relative lift. The statistical test produced a p-value of 0.01, indicating evidence of a statistically significant difference.

This experience strengthened my ability to use statistical evidence while avoiding unsupported conclusions.

---

## Interview Preparation Checklist

- [ ] Practise explaining LEFT JOIN using a simple example.
- [ ] Explain missing-data treatment and why different approaches are appropriate.
- [ ] Explain mean versus median using a skewed dataset.
- [ ] Explain p-values without saying they are the probability that the null hypothesis is true.
- [ ] Practise explaining a structured sales investigation.
- [ ] Practise both STAR stories aloud.
- [ ] Be prepared to explain the tools and results used in my projects.