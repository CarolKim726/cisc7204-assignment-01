# CISC7204 Assignment 01 — Data Analysis with Python

Coursework portfolio of **Wang Yatong** · University of Macau · 2026.

## Research questions and scope
How do vehicle/laptop characteristics relate to prices, and how can regression models predict insurance charges and house prices? Twelve completed lab notebooks cover importing data, wrangling, exploratory analysis, model development, and evaluation across six modules.

## Files and reproducibility
The repository deliberately uses a flat layout: notebooks, their named CSV inputs, and preview images are all at the repository root. The original coursework folders are kept unchanged locally. Setup-only JupyterLite cells have been adapted for desktop Python, and `../Dataset/` references now point to the CSV files alongside each notebook. Analytical tasks and original author credits are retained.

```bash
python -m pip install -r requirements.txt
jupyter notebook
```

Open a notebook from the repository root and run its cells from top to bottom. Start with `module06-practiceproj.ipynb` (insurance) or `module06-finalproj.ipynb` (house prices). Modules 01–05 contain the used-car and laptop lab progression. Some cells still use original online source URLs, so internet access can be required. See [data sources](DATA_SOURCES.md) and [validation notes](VALIDATION.md).

## Results to inspect
The submitted notebooks retain the student's recorded calculations and outputs, including fitted regressions and evaluation metrics. Preview figures below are extracted directly from Module 06 outputs; they are not newly invented results.

![Insurance analysis, figure 1](practiceproj-figure-01.png)
![House-price analysis, figure 1](finalproj-figure-01.png)

## Limitations and current status
This collection demonstrates course exercises on supplied samples. Associations and in-sample model fits do not establish causality or guarantee performance on new populations. Historic error outputs remain in some Module 04/05 notebooks; desktop setup adaptation is not a claim that every exercise was rerun successfully. Full portfolio website publication and genuine peer feedback are pending separately.

## Credits
Teaching material and dataset provenance: [DATA_SOURCES.md](DATA_SOURCES.md). Original IBM/Skills Network/Coursera contributor notices are preserved. Prepared for public portfolio browsing with AI assistance in organization/documentation; original coursework work is retained.
