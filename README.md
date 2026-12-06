# ElectoralAnalysis

**Canada 2025 federal election: what if seats were allocated with D'Hondt?**

On 28 April 2025 Canada elected its 343-seat House of Commons under **First-Past-The-Post (FPTP)**. This project takes the *same votes* and re-allocates the seats with the **D'Hondt** proportional method, treating each province/territory as one multi-member district. Then it measures how proportional each outcome is.

## Key results

| Party | FPTP (actual) | D'Hondt by province | D'Hondt national pool |
|---|---:|---:|---:|
| Liberal (LPC) | 169 | 156 | 152 |
| Conservative (CPC) | 144 | 144 | 143 |
| Bloc Québécois (BQ) | 22 | 22 | 21 |
| NDP | 7 | 19 | 21 |
| Green (GPC) | 1 | 2 | 4 |
| People's Party (PPC) | 0 | 0 | 2 |
| **Gallagher index** | **≈ 5.0** | **≈ 1.6** | **≈ 0.5** |

- About **13 seats move from the Liberals to the NDP and Greens**. CPC and BQ don't change.
- **No party gets a majority (172)** under either system. Under D'Hondt the Liberals are 16 seats short instead of 3, so the NDP goes from a marginal partner to a major one.
- Disproportionality comes from two sources: the **counting rule** (FPTP → D'Hondt removes most of it) and **district size** (small provinces and the 1-seat territories act as a hidden threshold of $1/(M+1)$).

## What the notebook covers

[`ElectoralAnalysisCA2025.ipynb`](ElectoralAnalysisCA2025.ipynb):

1. Load and clean Elections Canada's bilingual results table
2. Explore national and provincial vote shares
3. How D'Hondt works, with a worked example (Prince Edward Island, 4 seats)
4. Apply D'Hondt to every province
5. National result: FPTP vs D'Hondt, and possible majority coalitions
6. Proportionality with the Gallagher (least-squares) index
7. Sensitivity: Canada as a single 343-seat district
8. Conclusions and limitations

Charts are interactive (Plotly): hover for exact values, click legend items to toggle series.

### Implementation notes

- D'Hondt uses a **max-heap** (`heapq`) of current quotients $V_p/(s_p+1)$: $O(P + M \log P)$ time, $O(P)$ memory.
- The function is checked against a textbook example and the PEI quotient table with `assert`s.
- Province columns are mapped to codes through one explicit dictionary, guarded by an `assert`, so a column can't be read into the wrong province.
- *Independent* and *No Affiliation* votes (~0.2%) are excluded from seat allocation since they aren't party lists, but they still count in vote shares.

## Data

[`table_tableau08.csv`](table_tableau08.csv) is Elections Canada's official **Table 8: valid votes by political affiliation, per province and territory**, for the 2025 general election. Seats per province and the actual FPTP totals are hard-coded in the notebook.

## Repository contents

| File | Description |
|---|---|
| `ElectoralAnalysisCA2025.ipynb` | Full analysis |
| `table_tableau08.csv` | Source vote data |
| `DHondt_CA.pages` | Companion document (Apple Pages) |
| `requirements.txt` | Python dependencies |

## Getting started

Requires Python 3.10+ (the code uses `X | Y` type hints). Developed with Python 3.14.

```bash
git clone <repo-url>
cd ElectoralAnalysis
python3 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook ElectoralAnalysisCA2025.ipynb
```

## Limitations

- **Votes are held constant.** Under a proportional system people would vote less strategically, so real vote shares would likely be different.
- **No riding-level data.** FPTP results are the official totals, not recomputed.
- **D'Hondt slightly favours larger parties** compared to other proportional methods such as Sainte-Laguë. Comparing methods would be a natural next step.
- Exact quotient ties break alphabetically (none happen with this data).

## License

© 2026 Jose Miguel Santos Roldan. Licensed under [CC BY-NC-ND 4.0](LICENSE): you can share it with attribution, but not for commercial use and not in modified form.
