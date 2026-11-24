# AIML ZG528 – Assignment 1: Mesh Scout

Part A of Assignment 1 for AIML ZG528 (AI and ML for Robotics), BITS Pilani WILP.

**Scenario.** A small drone is dispatched by a utility's network management system to check a
flagged smart-meter node on an RF-mesh feeder before a field crew is sent. It localises against the
mesh itself: meter nodes are landmarks with known positions and broadcast IDs, and received signal
strength gives a rough range.

**Models.** M1 Velocity motion model + S4 Feature-based sensor model.

## Contents

| Path | What it is |
|---|---|
| `Assignment1_MeshScout.ipynb` | Code notebook, executed, with all outputs |
| `report/Assignment1_Report.pdf` | 4-page report |
| `report/report.html` | Source of the report |
| `figures/` | Figures written by the notebook and used in the report |

## Run

```bash
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace Assignment1_MeshScout.ipynb
```

Or open the notebook in Google Colab and run all cells. Seeds are fixed, so the numbers in the
report are reproduced exactly. The repeated-trials cell takes about a minute.

To rebuild the PDF, print `report/report.html` to PDF from a browser (A4, no headers or footers).

## Main results

- Commanded velocity alone drifts without limit: 11.8 m position spread after 108 m in calm air.
- One clear RSSI scan fixes position to 3.6 m RMS, and that error does not grow with distance.
- If the nearest node is obstructed by 15 dB, error rises to 11.2 m RMS and a robust likelihood
  does not recover it, because near nodes carry most of the position information.
- The obstructed node stands out in its own residual (3.6 sigma weak), which is the useful diagnostic.

All results come from simulation with assumed radio parameters, not from field measurements.
