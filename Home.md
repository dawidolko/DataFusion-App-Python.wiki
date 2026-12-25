# DataFusion

![DataFusion: a picture of the project above a band with its logo, its name and datafusion.dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/DataFusion-App-Python/images/banner.jpg)

DataFusion is a Python desktop application for preparing tabular data before modelling, built for the Data Warehousing course. You load a CSV file or one of two bundled datasets (UCI Adult and Chronic Kidney Disease), read descriptive statistics and correlations, replace values, extract sub-tables, handle missing values and duplicates, encode categorical columns, scale numeric columns and draw charts. The original data is kept next to the working copy, so a restore button undoes every change.

The whole application is one file, [`src/main.py`](https://github.com/dawidolko/DataFusion-App-Python/blob/main/src/main.py), with a FreeSimpleGUI (Tkinter) interface and Matplotlib charts embedded in the window.

**Project page:** [datafusion.dawidolko.pl](https://datafusion.dawidolko.pl/). This is a static GitHub Pages site that renders the README (description, screenshots, setup steps). The application itself does not run in the browser; it is a desktop program you run locally.

**Authors** (named in the app's "Creators & Info" tab): Dawid Olko and Piotr Smoła.

## Features

- Five tabs: Creators & Info, Data & Stats, Replacement & Subtable, Scaling & Visualization, Data Cleaning & Transformation
- Load a bundled dataset or browse for a CSV; save the current data back to CSV
- Statistics for numeric columns (including skewness and kurtosis from SciPy) and for categorical columns
- Pearson and Spearman correlation matrices side by side
- Sub-tables by row indices or ranges and selected columns, kept or excluded
- Replace a value in a column, or replace all values of a column
- Missing values: drop rows, or fill with mean, median or mode; duplicate removal
- Encoding: one-hot, binary or target encoding of a chosen column
- Standard or min-max scaling of selected columns
- Charts: histogram, box plot, bar chart, line plot, pie chart, viewable in a separate window and savable as an image
- Restore original data at any point

![The DataFusion main window with a loaded dataset](https://raw.githubusercontent.com/dawidolko/DataFusion-App-Python/main/src/assets/main_view.png)

![Histogram of the scaled age column with value labels](https://raw.githubusercontent.com/dawidolko/DataFusion-App-Python/main/src/assets/charts.png)

![Pearson and Spearman side by side](https://raw.githubusercontent.com/dawidolko/DataFusion-App-Python/main/src/assets/correlation_results.png)

## Tech stack

From [`src/requirements.txt`](https://github.com/dawidolko/DataFusion-App-Python/blob/main/src/requirements.txt): FreeSimpleGUI (>=5.1,<6), pandas, NumPy, scikit-learn, SciPy, Matplotlib, Pillow. Tkinter must be available in the Python install. The website uses Jekyll with the `jekyll-theme-midnight` theme.

Dependency licences are listed in [`CREDITS.md`](https://github.com/dawidolko/DataFusion-App-Python/blob/main/CREDITS.md); FreeSimpleGUI is LGPL-3.0-or-later and used unmodified.

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]
