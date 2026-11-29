# ML2 Semestral Project: what is better data worth?

A betting company sets its odds with predictions of football matches. It currently predicts from a basic data set (teams, date, goals, result) and has been offered a richer data set with match statistics and bookmaker odds. This project determines the **maximum yearly price the company should pay for the richer data in each market (country)**.

## Result

On the untouched test season 2024/25, the extended data raises the accuracy of our XGBoost model from **55.5% to 57.0%** (+1.5 percentage points, 95% interval +0.5 to +2.4). Almost all of this gain comes from the bookmaker odds; the match statistics add practically nothing. The extended model is level with the betting market, but does not beat it.

With the assignment's profit model, the data is worth **about USD 3,300 to 5,300 per market and year, USD 46,600 for all 11 markets** (95% interval USD 19,700 to 75,000). The markets do not differ measurably in how much the data helps, so every market is priced from the pooled accuracy gain, and we recommend buying the data for all 11 markets at or below these prices.

## Approach

1. **Data.** 6 seasons (2019/20 to 2024/25) of 21 leagues in 11 countries, about 42,500 matches, cleaned and validated in detail. This includes corrected input errors and the removal of 41 matches whose result was awarded without the match being played.
2. **Target.** Whether a match ends with more than 2.5 goals (over/under 2.5), a binary classification with almost exactly balanced classes.
3. **Features.** Every feature uses only information known before kick-off:
   - **Baseline (41 features)** from the current data: recent and long-term form of both teams, Elo strength ratings, the scoring level of the division, and a flag for the Covid period behind closed doors.
   - **Extended (47 more)** from the richer data: form in shots, shots on target, corners, fouls and cards, and probabilities derived from the opening odds.
4. **Models.** XGBoost as the main model and logistic regression as a benchmark, each trained once on the baseline features (accuracy A0) and once on all features (accuracy A1). The split is by time: train 2020/21 to 2022/23, validate on 2023/24, test once on 2024/25.
5. **Price.** The profit-maximising margin is derived analytically and verified numerically. The maximum price for a market is the increase in yearly profit from A0 to A1.

## Repository

| Path | Content |
|---|---|
| `modelling/semestral_project.ipynb` | **the final notebook**: all sections, runs from top to bottom; this is what we submit |
| `modelling/` | also the three development notebooks of sections 5 to 9 and instructions for running the notebook (`modelling/README.md`) |
| `HANDOVER.txt` | the decisions and warnings behind the work, written when sections 5 to 9 were handed over |
| `notes.txt` | description of the original data columns, from the data provider |
| `requirements.txt` | Python packages |

The data is not in the repository. Unzip the course data (`football_data.zip`) into `modelling/data/`, next to the notebook; see `modelling/README.md`.
