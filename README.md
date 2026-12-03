# AAL Q4 2020 Sales Analysis & Strategic Recommendations

Analyze fourth-quarter 2020 apparel sales across Australian states, demographic groups, and times of day to identify top-performing regions, evaluate temporal trends, and support data-driven strategies for underperforming markets.

## Project Structure

- `AAL_Q4_Sales_Analysis.ipynb` — Main Jupyter notebook containing data wrangling, normalization, `groupby` chunking, descriptive statistics, segment rankings, and time-series resampling.
- `AusApparalSales4thQrt2020.csv` — Q4 2020 transactional sales dataset (`7,560` rows × `6` columns: `Date`, `Time`, `State`, `Group`, `Unit`, `Sales`).
- `README.md` — Project overview, notebook walkthrough, key findings, and setup instructions.

## Notebook Walkthrough

1. **Code Cell 1 — Load & Inspect Data:** Imports `pandas`, `numpy`, `matplotlib`, `seaborn`, and `MinMaxScaler`, sets the `whitegrid` theme, loads `AusApparalSales4thQrt2020.csv`, and previews the first 5 rows.
2. **Code Cell 2 — Check Missing Values & Clean Data:** Audits completeness with `isna()` / `notna()` (`7,560` non-null records, `0` missing), strips whitespace from `Time`, `State`, and `Group`, parses `Date` to `datetime64`, and sorts chronologically.
3. **Code Cell 3 — Apply Min-Max Normalization:** Scales `Unit` and `Sales` into `[0, 1]` (`Unit_Norm`, `Sales_Norm`) via `MinMaxScaler` while preserving relative proportions.
4. **Code Cell 4 — GroupBy Usage (Split–Apply–Combine):** Chunks the unified table along `State` and `Group` using `df.groupby(['State', 'Group'], as_index=False)[['Unit', 'Sales']].sum()` instead of `merge()`, avoiding duplicate rows and preserving the original DataFrame.
5. **Descriptive Statistics:** Computes `Mean`, `Median`, `Mode`, and `Standard Deviation` for `Unit` and `Sales`.
6. **Code Cell 5 — State, Group & Time-of-Day Rankings:** Aggregates and sorts total `Unit` and `Sales` by `State`, `Group`, and `Time`.
7. **Code Cell 6 — Weekly, Monthly & Quarterly Reports:** Indexes by `Date` and resamples `Unit` and `Sales` into weekly (`W`), month-end (`ME`), and quarter-end (`QE`) totals.
8. **Code Cell 7 — State-wise & Group-wise Sales Bar Charts:** Plots side-by-side grouped bar charts comparing total `Sales` across `State` (by `Group`) and `Group` (by `State`).
9. **Code Cell 8 — Time-of-the-Day Analysis:** Plots an ordered bar chart comparing `Morning`, `Afternoon`, and `Evening` total `Sales`.
10. **Code Cell 9 — Box Plot & Distribution:** Plots `Sales` quartiles/spread by `State` alongside an overall `Sales` histogram with KDE.
11. **Code Cell 10 — Daily, Weekly, Monthly & Quarterly Charts:** Builds a 2×2 dashboard visualizing Q4 2020 `Sales` across daily, weekly, monthly, and quarterly horizons.

## Key Findings (from Executed Cells)

### Descriptive Statistics (`7,560` records)

| Metric | Unit | Sales |
| :--- | ---: | ---: |
| **Mean** | 18.01 | $45,013.56 |
| **Median** | 14.00 | $35,000.00 |
| **Mode** | 9.00 | $22,500.00 |
| **Standard Deviation** | 12.90 | $32,253.51 |

Both `Unit` and `Sales` exhibit a right-skewed distribution (`Mean > Median > Mode`).

### State-Wise Performance

| State | Total Units | Total Sales |
| :--- | ---: | ---: |
| **VIC** | 42,226 | $105,565,000 |
| **NSW** | 29,988 | $74,970,000 |
| **SA** | 23,543 | $58,857,500 |
| **QLD** | 13,367 | $33,417,500 |
| **TAS** | 9,104 | $22,760,000 |
| **NT** | 9,032 | $22,580,000 |
| **WA** | 8,861 | $22,152,500 |

- **Top markets:** `VIC`, `NSW`, and `SA` account for the majority of Q4 2020 revenue.
- **Underperforming markets:** `WA`, `NT`, and `TAS` trail significantly and represent primary targets for promotional or expansion strategies.

### Demographic Group & Time-of-Day Performance

- **Demographic Groups:** Revenue is closely balanced across all four segments—`Men` ($85,750,000 / 34,300 units), `Women` ($85,442,500 / 34,177 units), `Kids` ($85,072,500 / 34,029 units), and `Seniors` ($84,037,500 / 33,615 units).
- **Time of Day:** `Morning` ($114,207,500 / 45,683 units) and `Afternoon` ($114,007,500 / 45,603 units) slightly outperform `Evening` ($112,087,500 / 44,835 units).

### Temporal Performance (Q4 2020)

| Period | Total Units | Total Sales |
| :--- | ---: | ---: |
| **October 2020** | 45,716 | $114,290,000 |
| **November 2020** | 36,273 | $90,682,500 |
| **December 2020** | 54,132 | $135,330,000 |
| **Q4 2020 Total** | **136,121** | **$340,302,500** |

## Executive Recommendations

- **Boost Low-Revenue States (`WA`, `NT`, `TAS`):** Run targeted regional discounts and digital campaigns, focusing particularly on Women's apparel in `WA` and Seniors' apparel in `NT`.
- **Fix the November Slump:** Introduce early-November pre-holiday promotions and loyalty rewards to bridge the ~20% drop between October (`$114.29M`) and November (`$90.68M`).
- **Optimize Evening Sales:** Trigger personalized "Next Best Offer" SMS/email notifications in the late afternoon (4–6 PM) to lift evening conversions.

## Getting Started

1. Activate the virtual environment:
   ```powershell
   .\venv\Scripts\Activate.ps1
   ```
2. Launch JupyterLab:
   ```powershell
   jupyter lab
   ```
3. Open `AAL_Q4_Sales_Analysis.ipynb` and run all cells.
