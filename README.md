# Heart Disease Data Visualization (UCI Cleveland Dataset)

An exploratory data analysis of 303 patients from the Cleveland Clinic heart disease dataset, using Python, pandas and Matplotlib. The notebook loads and checks the data, builds a set of charts, and writes up what each one shows.

![Age vs. maximum heart rate, colored by disease severity](images/age_vs_max_heart_rate_by_severity.png)

## Questions I explored

- Who is in this sample, and how are ages and cholesterol distributed?
- Are there outliers, and which chart shows them best?
- How do age, maximum heart rate and cholesterol relate to each other?
- How common is heart disease in the sample, and how severe is it?
- Which measurements move together with disease severity?

## Key findings

- **The sample centers on middle-aged adults.** Ages run from 29 to 77, with the middle half of patients between 48 and 61.
- **Maximum heart rate falls with age.** Age and maximum heart rate have a clear negative correlation (about -0.39), with a few outliers, such as a patient in their late 20s above 200 bpm.
- **Cholesterol has a few extreme high values.** The median is about 240 mg/dl, and four patients sit far above the upper whisker (roughly 395 to 560).
- **About 46% of patients show some degree of heart disease.** Most of those fall in the milder severity categories, and the severest category is the smallest group.
- **No single measurement explains disease severity.** Cholesterol on its own has almost no correlation with severity (about 0.07). The strongest correlations are with the number of major vessels flagged on fluoroscopy (`ca`), thalassemia test result (`thal`), exercise-induced ST depression (`oldpeak`) and chest pain type (`cp`), which supports the idea that heart disease risk comes from several factors together.

## What the notebook covers

1. **Loading and checking the data**: column names, the `?` marks read as missing values, shape, types, summary statistics, and missing-value counts (6 missing values, in `ca` and `thal`).
2. **Six single-chart views**: histogram, box plot, scatter plot, bar chart, pie chart and line chart, each with a short written interpretation of patterns and outliers.
3. **Multi-variable views**: a four-panel subplot, a scatter plot colored by disease severity, a correlation heatmap built with Matplotlib only, and a box plot of cholesterol by severity.
4. **Conclusions** that pull the charts together.

## Files

| File | What it is |
|---|---|
| `heart_disease.ipynb` | The analysis notebook, with charts and write-ups |
| `processed.cleveland.data` | The Cleveland subset (303 patients, 14 columns, no header row) |
| `heart-disease.names` | UCI's description of the columns |
| `images/` | Chart used in this README |

## How to run it

1. Install Python 3 and Jupyter, plus the libraries: `pip install pandas numpy matplotlib jupyter`
2. Keep `heart_disease.ipynb` and `processed.cleveland.data` in the same folder.
3. Run `jupyter notebook` and open `heart_disease.ipynb`.

## Limitations

- The sample is small (303 patients) and comes from a single site, so these results describe this dataset rather than patients in general.
- Six values (4 in `ca`, 2 in `thal`) are missing. None of the charted columns (age, cholesterol, max heart rate, severity) have gaps, and the correlation heatmap ignores missing values pair by pair.
- Correlations here show which measurements move together, not what causes disease.
- This is a learning project on a research dataset, not medical advice.

## Data source and credit

Janosi, A., Steinbrunn, W., Pfisterer, M., & Detrano, R. (1989). *Heart Disease* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C52P4X. Licensed under CC BY 4.0.

## Author

[Your name] · [LinkedIn URL] · [Email]
