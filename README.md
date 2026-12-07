# US Accidents (2016-2023): when, where and why do severe accidents happen?

Final project, Programming for Data Science (ESILV). KDD process on a 500,000-accident
sample: cleaning, 4 queries (groupby, pattern mining, Prophet forecast, K-Means hotspots)
and a Dash dashboard.

**Team:** Nathan Belaisch, Dimitri Gourio, Raphaël Herz, Alan Cocusse, Erwan Berthelot (team head: GOURIO)

## Repository
| Path | Content |
|---|---|
| `notebooks/GOURIO_notebook.ipynb` | Final notebook (all functions + `main`) |
| `notebooks/archive/` | Earlier versions |
| `docs/GOURIO_dashboard.html` | Static export of the dashboard |
| `docs/GOURIO_slides.pdf` | Slides |
| `data/` | Dataset (see `data/README.md`) |
| `figures/` | Main charts |

## Main results
## Main results

| Question | Result |
|---|---|
| Where? | California, Florida and Texas hold 41.5% of the accidents of the sample. In California, the 7 largest of the 14 K-Means zones hold 83% of the accidents (Los Angeles alone: 31.2%). |
| When? | A weekend day has about half the accidents of a weekday (Saturday 8.7%, Sunday 7.2%, against 16 to 18% for each weekday). Peaks on weekdays at 7-8h and 15-17h. |
| Which conditions? | 30.4% of the highway accidents are severe, against 12.7% on local roads. Best rule on 2020-2023: Road=Highway + Temp=Hot -> Severe (lift 1.82). |
| Forecast | Prophet on December 2022: MAE of 55.6 accidents per day, against 102.5 for the "same day last week" baseline. |

![Rate of severe accidents per road type](figures/severe_rate_road_type.png)
![Number of accidents per hour and day of the week](figures/heatmap_hour_day.png)

## How to run
**Colab:** [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Erwanb10/US_Accidents_analysis/blob/main/notebooks/GOURIO_notebook.ipynb)
Upload the data file when asked, then Run all (about 1 min).
**Local:** `pip install -r requirements.txt`, then run the notebook from `notebooks/`.

## Limits
Severity depends on the source; 2023 is incomplete (Jan-Mar); sample, not absolute counts.

## Data and references
US Accidents (Moosavi et al.), CC BY-NC-SA 4.0, research use only. See `data/README.md`.