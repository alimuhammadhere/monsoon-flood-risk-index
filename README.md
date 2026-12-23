# Monsoon Flood Risk: Rain Intensity Meets Saturated Soil

**Question:** Why does the same amount of monsoon rain flood one week and drain safely another week?

## Why this matters

Floods depend on how wet the soil already is. After weeks of rain, new downpours run off instead of soaking in. This project builds a simple risk index from rainfall intensity and antecedent soil moisture.

## Method

Soil moisture is updated monthly with rain adding and drainage removing water. Risk combines rainfall intensity with saturation, and high-risk months are flagged above an index of 70.

## Data

`data/sample_data.csv` contains 36 months of **illustrative sample data**,
generated to demonstrate the method with realistic seasonal patterns. It is
not measured data and must not be quoted as a real finding.

To make this a real study, replace the sample with: PMD rainfall records, Flood Forecasting Division bulletins, and NDMA flood reports.

## Run it

```bash
python3 src/analysis.py
python3 -m pytest tests/ -q   # optional, if pytest is installed
```

Outputs are written to `results/summary.md` and `results/chart.svg`.
No third-party packages are required; the analysis uses only the Python
standard library.

## Limitations

Illustrative data only. Real warnings need river gauges, dam releases, drainage capacity, and settlement exposure maps.

## Author

Ali Muhammad, BSc Computer Science student at SZABIST University, Islamabad.
Part of a series of small real-world data projects about Pakistan.
