# FAQ

### Can I use DataFusion in the browser at datafusion.dawidolko.pl?

No. That domain serves a static GitHub Pages page built from the README. DataFusion is a desktop application; clone the repository and run it locally.

### The bundled datasets fail to load or the logo is missing.

`src/main.py` uses paths relative to the working directory: `assets/logo.png` and `../database/adult/adult.data`, `../database/chronic/kidney_disease.csv`. Run it from inside `src/` (`cd src && python main.py`). Starting it as `python src/main.py` from the repository root, as the README and the Docker image do, breaks these paths.

### I get `ModuleNotFoundError: No module named '_tkinter'`.

FreeSimpleGUI needs Tkinter. Install your platform's Tk package (for example `python3-tk` on Debian or Ubuntu) or use a Python build that includes it.

### The README says Adult has 48,842 rows, but the app shows fewer.

48,842 is the UCI total for `adult.data` plus `adult.test`. The app loads only `adult.data` (32,561 rows).

### Is the kidney dataset loaded from the ARFF files?

No. The app reads `database/chronic/kidney_disease.csv` (400 rows). The ARFF files and the info file are kept for reference.

### How do I undo a transformation?

Use **Restore Original Data** on the Data & Stats tab, or **Restore Original** on the scaling panel. The loaded data is kept in memory until you load another file.

### How do I see the window when running in Docker?

The container draws on the host's X server. On Linux allow it with `xhost +local:docker`; on macOS install XQuartz, allow network clients and set `DISPLAY=host.docker.internal:0`.

### What does target encoding use as the target?

You pick a target column; each category is replaced by the mean of that target within the category (`df.groupby(column)[target].mean()`), so the target column must be numeric.
