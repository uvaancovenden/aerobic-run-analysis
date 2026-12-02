# Aerobic Run Telemetry Analysis

A concise exploratory data analysis of a single outdoor running session recorded with a Xiaomi Smart Band 9 Active. The project examines distance, pace, heart-rate zones, energy expenditure, cadence, stride, and kilometer splits.

![Aerobic run summary](aerobic_run_summary.png)

## Key Findings

- **Distance:** 3.92 km
- **Duration:** 24 minutes 38 seconds
- **Average pace:** 6:16 per km
- **Average / maximum heart rate:** 156 / 174 bpm
- **Fastest split:** Kilometer 3 at 5:35 per km
- **Cadence:** 149 steps per minute
- **Estimated stride length:** 106 cm
- **Active energy:** 203 kcal (51.8 kcal/km)

## Project Structure

```text
.
├── data/
│   └── aerobic-run.csv
├── notebook/
│   └── analysis.ipynb
├── aerobic_run_summary.png
├── requirements.txt
└── README.md
```

## Tools Used

- Python
- pandas
- NumPy
- Matplotlib
- Jupyter Notebook

## Getting Started

### 1. Create a virtual environment

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

### 2. Install dependencies

```powershell
python -m pip install -r requirements.txt
```

### 3. Run the notebook

```powershell
jupyter notebook notebook/analysis.ipynb
```

## Data Privacy

The dataset includes workout telemetry only. It contains no account or personal identifier. Metrics may vary with device calibration, sensor placement, and environmental conditions.

## Methodology

- Heart-rate-zone share is calculated from recorded zone durations relative to total session duration.
- Kilometers splits are visualized using each split's pace in seconds per kilometer.
- Energy and step densities are normalized per kilometer for easier interpretation.

## License

This project is available under the MIT License. See `LICENSE` for details.
