# `modelling/`

| Notebook | What it is |
|---|---|
| `semestral_project.ipynb` | **the final notebook** with all sections 1 to 9; this is what we submit |
| `baseline.ipynb` | development version of sections 5 and 6.1 (split, baseline models) |
| `models_extended.ipynb` | development version of sections 6.2, 6.3 and 8.1 (extended models, comparison, model checks) |
| `models_final_part.ipynb` | development version of sections 7, 8.2 and 9 (prices, price checks, conclusion) |

The three development notebooks were merged into `semestral_project.ipynb` together with the fixes from their reviews. They are kept for reference only; all further changes go into `semestral_project.ipynb`.

## Running the final notebook

1. Create an environment and install the packages (Python 3.12), from the main folder of the repository:

   ```
   python -m venv .venv
   .venv\Scripts\activate
   pip install -r requirements.txt
   ```

   On macOS or Linux the second line is `source .venv/bin/activate`.
2. Unzip `football_data.zip` from MS Teams into `data/` in this folder, so that the files are at `modelling/data/<country>/<league>/<season>.csv`.
3. Open `semestral_project.ipynb` and run all cells from top to bottom. It takes about 10 minutes, most of it the tuning of the baseline XGBoost in Section 6.1. Section 4.6 writes the model data to `exports/` in this folder and the models are trained on exactly that data.

Neither `data/` nor `exports/` is in the repository; never commit them. Before submitting, run the notebook once from top to bottom and save it, so the saved outputs match the code.

## Git routine

1. `git pull` before you start.
2. Only one person edits `semestral_project.ipynb` at a time; say so in the team chat.
3. Commit and push the same day. If `git push` is rejected, run `git pull` and push again. Never use `git push --force`.
