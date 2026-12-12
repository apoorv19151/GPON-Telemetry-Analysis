## GPON Telemetry Analysis

Exploratory analysis of 104,344 samples from one optical network terminal. The notebook profiles four device states, converts 19 counters to per-second rates, and screens telemetry for early signs of state exits.

The correlation between laser bias current and upstream frame rate weakened from −0.83 to −0.05 after accounting for hourly variation. The analysis uses observed state exits as its outcome.

## Run locally

Place `ont_metrics_data.csv` next to the notebook, install the dependencies with 

`python3 -m pip install jupyterlab pandas numpy matplotlib`

then run

`python3 -m jupyterlab` and open `GPON_Telemetry_Analytics.ipynb`

The raw telemetry CSV is kept local.
