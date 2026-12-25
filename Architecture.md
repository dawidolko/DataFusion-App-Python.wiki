# Architecture

## Folder structure

```text
DataFusion-App-Python/
├── src/
│   ├── main.py            the whole desktop application
│   ├── requirements.txt
│   └── assets/            logo and screenshots
├── database/
│   ├── adult/             adult.data, adult.test, adult.names, old.adult.names, Index
│   └── chronic/           kidney_disease.csv, ARFF versions, info file
├── docs/                  course documentation (DOCX, PDF) and readme assets
├── .tools/docker/         Dockerfile and compose file for the desktop app
└── site files             _config.yml, _layouts/, _includes/, _sass/, _data/, assets/,
                           a11y/, CNAME, 404.html, sitemap.xml, robots.txt, llms.txt
```

The application and the website share the repository but do not depend on each other.

## Application structure (`src/main.py`)

The file has three parts:

1. **Data functions**: `load_dataset`, `compute_statistics`, `compute_correlation`, `extract_subtable`, `replace_values`, `replace_all_values`, `handle_missing_values`, `remove_duplicates`, `one_hot_encoding`, `binary_encoding`, `target_encoding`, `scale_columns`, `generate_plot`, `save_dataframe_to_csv`, `save_plot_as_image`.
2. **Layout**: five `sg.Tab` layouts in one `sg.TabGroup`, 1200x800 window.
3. **Event loop**: reads window events and calls the data functions on the global `df`. `original_df` holds the loaded data for **Restore Original Data**.

![Missing values, duplicates and encoding controls](https://raw.githubusercontent.com/dawidolko/DataFusion-App-Python/main/src/assets/data_cleaning_transformation.png)

## Data flow

```mermaid
flowchart LR
    A[database/adult/adult.data] --> L[load_dataset]
    K[database/chronic/kidney_disease.csv] --> L
    C[user CSV] --> L
    L --> O[original_df]
    L --> D[df working copy]
    D --> S[statistics, correlation tables]
    D --> T[replace, subtable, missing values, duplicates, encoding, scaling]
    T --> D
    D --> P[Matplotlib chart in window]
    P --> I[PNG file]
    D --> F[CSV file]
    O -->|Restore| D
```

When a bundled dataset loads, `?` is turned into missing values and known numeric and categorical columns get their dtypes.
