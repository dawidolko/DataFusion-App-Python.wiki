# Getting Started

## Prerequisites

- Python 3.10 or newer (README)
- Tkinter in that Python install (`python -m tkinter` opens a test window if it is there)

## Clone and install

```bash
git clone https://github.com/dawidolko/DataFusion-App-Python.git
cd DataFusion-App-Python
pip install -r src/requirements.txt
```

## Run

Start the app from inside `src/`:

```bash
cd src
python main.py
```

The code opens `assets/logo.png` and the bundled datasets at `../database/...` relative to the current directory, so these paths only resolve when the working directory is `src/`. The README's `python src/main.py` from the repository root does not find them (see [[FAQ]]).

On the start screen click **Go to data**. In **Data & Stats** pick *Adult Dataset* or *Kidney Disease Dataset*, or choose **Custom CSV File** and use **Browse...**, then click **Load Data**.

## Docker

[`.tools/docker/`](https://github.com/dawidolko/DataFusion-App-Python/tree/main/.tools/docker) builds a `python:3.12-slim` image with Tk and X11 libraries and runs `python src/main.py`. The window is drawn on the host's X server:

```bash
cd .tools/docker
xhost +local:docker                    # Linux, once
docker compose up --build

xhost + 127.0.0.1                      # macOS with XQuartz
DISPLAY=host.docker.internal:0 docker compose up --build
```

The Docker README is in Polish. There are no tests, build step or lint configuration in the repository.
