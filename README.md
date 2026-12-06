<p align="center">
  <img src="docs/project-banner.svg" width="960" alt="PhonePe Data Insights · Digital payments by state, district, and quarter">
</p>

# PhonePe Data Insights

Explore public PhonePe Pulse transaction and device data by quarter in an interactive Streamlit dashboard. The app reads the three CSV snapshots included here.

## What to explore

- **Top states and districts** — compare the top 10 in each view by transaction amount.
- **Device brands** — see the top brands by reported user count.
- **Quarterly summary** — check transaction volume, total amount in rupees, and the number of device brands in the filtered data.

## Run locally

From the repository root, in a Python environment:

```bash
python -m pip install streamlit pandas plotly
python -m streamlit run app.py
```

Start with [the analysis notebook](PhonePe%20Data%20Insights.ipynb) for the analysis and [app.py](app.py) for the dashboard implementation.

## Data files

| Snapshot | Focus |
| --- | --- |
| [State transactions](state_transaction_data.csv) | Transaction counts and amounts by state. |
| [District transactions](district_transaction_data.csv) | Local transaction activity for district comparisons. |
| [State user devices](state_user_device_data.csv) | Reported usage by device brand. |
