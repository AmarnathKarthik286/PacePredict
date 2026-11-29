# PacePredict — F1 Race Strategy Simulator

PacePredict is a group project that uses Formula 1 lap data to train lap-time models, simulate pit-stop strategies, and compare the model's recommended strategy with a team's real race decision. It includes a data and model pipeline, backtesting reports, and an interactive Streamlit app.

## What it does

1. Downloads race lap data with FastF1 and prepares the datasets.
2. Builds driver pace baselines and lap-level model features.
3. Trains and compares candidate models for predicting lap-time changes.
4. Searches valid one-stop and two-stop strategies using the trained model.
5. Backtests recommendations against races held out by season.
6. Lets you explore the simulator and its results in a Streamlit interface.

## Project layout

```text
.
├── 01_download_data.py       # Download raw race data
├── 02_build_dataset.py       # Clean data and build model datasets
├── 03_train_models.py        # Train and compare models
├── 04_backtest.py            # Evaluate strategy recommendations
├── 05_app.py                 # Streamlit application
├── f1sim/                    # Reusable simulation and plotting code
├── data/
│   ├── raw/                  # Raw race data by season and round
│   ├── laps.csv              # Processed lap data
│   ├── model_laps.csv        # Model-ready lap data
│   ├── pit_loss.csv          # Pit-stop time loss by circuit
│   ├── races.csv             # Race metadata
│   └── circuits.json         # Optional circuit outlines
├── reports/
│   ├── 03_models/            # Model evaluation tables and figures
│   └── 04_backtest/          # Backtest tables and figures
├── presentation/             # Project report
├── race_view.html            # Animated race view
├── requirements.txt
└── run_app.bat               # Windows app launcher
```

Training creates model files under `models/`. Those generated model files are excluded from Git; run the pipeline locally to create them.

## Requirements

- Python 3.10 or newer
- pip
- Internet access when downloading or refreshing data with FastF1

## Install

Clone this repository and enter its folder:

```bash
git clone https://github.com/AmarnathKarthik286/PacePredict.git
cd PacePredict
```

Create and activate a virtual environment.

**Windows PowerShell:**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS/Linux:**

```bash
python -m venv .venv
source .venv/bin/activate
```

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

## Run the data and model pipeline

Run these commands from the project root, in order, when you want to rebuild the data, train the model, and generate backtest results:

```bash
python 01_download_data.py
python 02_build_dataset.py
python 03_train_models.py
python 04_backtest.py
```

The repository includes prepared data and reports. The download step can take time; run it when you need to refresh or rebuild the raw data.

## Run the app

After training the model, start the Streamlit app:

```bash
streamlit run 05_app.py
```

On Windows, you can use the launcher instead:

```bat
run_app.bat
```

To optionally download circuit outlines used by the track visualization, run:

```bash
python f1sim/fetch_circuits.py
```

If outlines are unavailable, the app uses a generic track shape.

## Method and limitations

- The data split is by season rather than random rows, reducing leakage between laps from the same race.
- The model is built for dry-weather laps; wet or incomplete segments are excluded from the pipeline.
- Safety-car effects, weather changes, traffic, and track position are not fully modeled.
- Strategy comparisons are predictions and should be interpreted with the model's validation error in mind.
- There is no automated test suite in this repository yet.

## Data and group-project attribution

Lap data is collected through [FastF1](https://docs.fastf1.dev/). This is a collaborative group project. The original group repository and its history are available at [ssk1504/Machine-Learning-based-F1-Performance-Simulator](https://github.com/ssk1504/Machine-Learning-based-F1-Performance-Simulator).

## License

No license is currently included. Please agree on licensing with the other project contributors before adding one or reusing the project under different terms.
