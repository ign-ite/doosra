# T20 Oracle

Predict the winner of a T20 cricket match before the first ball, using only what is known at the toss: the two teams, venue, toss result, competition and each side's history up to that point. Trained on 12,559 historical matches from [Cricsheet](https://cricsheet.org/).

**Headline result:** the best model (XGBoost) gets 68.4% accuracy, log loss 0.603, on a chronological holdout of the most recent 2,442 matches. An earlier version of this project reported ~73%; that number was inflated by data leakage and is wrong. ~68% is the honest figure. Details are in [Results and limitations](#results-and-limitations).

## How it works

```
Cricsheet JSON  ->  feature_eng.py  ->  t20_features_full.csv  ->  train.ipynb  ->  backend/models/*.pkl  ->  FastAPI /predict
```

**Data.** `backend/app/feature_eng.py` reads every `*.json` file in the data folder, keeps those with `info.match_type == "T20"`, and sorts them by match date. Matches with no winner are skipped.

**Features.** One row per match, 22 features. The target is `match_winner_teamA` (1 if the first-listed team won).

| Group | Features | How it is computed |
| --- | --- | --- |
| Categorical | `teamA`, `teamB`, `venue`, `toss_winner`, `toss_decision`, `competition` | Straight from the match metadata |
| Recent results | `teamA_win_pct_last5`, `teamB_win_pct_last5` | Win rate over the team's last 5 matches (0.5 if no history) |
| Recent scoring | `team{A,B}_avg_runs_scored`, `team{A,B}_avg_runs_conceded` | Mean innings total over the last 5 matches (defaults 150 / 160) |
| Head to head | `teamA_vs_teamB_h2h` | Team A's win rate in earlier meetings listed in the same team order |
| Venue | `venue_win_bias_teamA`, `venue_win_bias_teamB` | The team's share of all earlier wins at this venue |
| Toss | `toss_helped_win_rate`, `batting_first_win_pct`, `toss_decision_match_teamA/B` | Toss winner's past win rate after winning the toss; global batting-first win rate; flag for "chose to bat and recent win rate > 0.5" |
| Home | `is_home_teamA` | 1 if the team name appears in the venue name |
| Player form | `teamA_form_score`, `teamB_form_score` | Sum over the listed players of a per-player score from `player_tracker.py` |

The player form score is mean batter runs over the player's last 5 deliveries faced, plus mean wickets over their last 5 deliveries bowled, plus 0.1 per Player of the Match award. It works per delivery, not per match, which is a known weakness.

**No leakage, by construction.** `feature_engineering()` walks the matches in date order and keeps running trackers (team results, runs, head-to-head, venue, toss, player stats). For each match it first reads the trackers to build the feature row, and only then updates them with that match's outcome (`feature_eng.py`, the block after `data.append`). So every feature comes from strictly earlier matches.

**Models.** `Notebooks/train.ipynb` splits the rows chronologically (oldest 80% train, newest 20% test), fits an `OrdinalEncoder` on the categorical columns and a `StandardScaler` on the numeric columns using the training set only, then trains Logistic Regression, Random Forest and XGBoost. The two tree models are tuned with `GridSearchCV` (3-fold, accuracy). All three are scored on the holdout with accuracy, log loss and Brier score. The tuned XGBoost model, the encoder and the scaler are pickled to `backend/models/`.

**API.** `backend/app/api.py` loads the three pickles and exposes `POST /predict`. It takes the six categorical fields only; see the limitation below.

Other files in `backend/app/` are not part of the pipeline: `retr_df.py` (dumps match metadata to CSV), `match_id_mapper.py` and `pitch_conditions.py` (unfinished ESPNcricinfo scraping experiments for match ids and pitch type), `check.py` (prints the feature CSV shape).

## Results and limitations

Trained and evaluated on 12,559 T20 matches from [Cricsheet](https://cricsheet.org/) (T20 internationals plus major franchise leagues, downloaded November 2026). Evaluation is on a chronological holdout: the models train on the oldest 80% of matches and are tested on the most recent 20% (2,442 matches, May 2025 to November 2026), with all preprocessing fit on the training set only.

| Model | Accuracy | Log loss | Brier score |
| --- | --- | --- | --- |
| Logistic Regression | 0.673 | 0.608 | 0.210 |
| Random Forest | 0.677 | 0.619 | 0.215 |
| XGBoost | 0.684 | 0.603 | 0.208 |

An earlier version of this README reported ~73% accuracy (log loss 0.54, Brier 0.18). Those numbers were inflated by data leakage and have been corrected:

- **Form features included the match being predicted.** Player stats (runs, wickets and Player of the Match) were folded into the "recent form" features *before* those features were computed for the match, so the model effectively saw how the match went before predicting it. Fixing this alone drops accuracy from ~74% to ~60-62% under the original random split.
- **Matches were processed in arbitrary file order**, so "recent" history could include future matches. They are now processed in date order.
- **Random train/test split** replaced with a chronological one, and the label encoders and scaler are now fit on the training set only.
- No-result matches (no winner to predict) are skipped instead of being labelled as losses.

Under the original random-split protocol but with the leakage fixed, accuracy is ~62%; the chronological holdout above (~67-68%) reflects realistic "predict the next matches" performance, since recent matches have fully informed history features.

Known limitations:

- **The API does not use live form.** `/predict` overwrites all 16 numeric features with hard-coded averages (`dummy_values` in `backend/app/api.py`), so served predictions are driven only by teams, venue, toss and competition. The table above does not describe the served model's accuracy.
- **The committed artifacts predate the leakage fix.** The files in `backend/models/` were saved before the pipeline was corrected, so the API currently serves the old, leaky model. They need regenerating with `Notebooks/train.ipynb`.
- **Regenerating them currently breaks the API.** The notebook now saves a single `OrdinalEncoder` and a scaler fit on the numeric columns only, while `api.py` still expects a dict of per-column label encoders and a scaler over all 22 columns. `api.py` needs updating to match before the retrained model can be served.
- **No baseline yet.** There is no "always pick the toss winner" or "pick the team with the better recent record" number to compare 68% against.
- The notebook is committed without cell outputs, so the table above cannot be read off the repo; reproducing it requires the data.

## Run it

```bash
git clone https://github.com/ign-ite/t20-oracle.git
cd t20-oracle
```

**Dependencies.** `backend/req.txt` is a full environment freeze from a Windows machine (it pins `pywin32` and is UTF-16 encoded), so it will not install as-is on macOS or Linux. The packages the code actually imports are `pandas`, `numpy`, `scikit-learn`, `xgboost`, `joblib`, `fastapi`, `uvicorn` and `pydantic`, plus Jupyter for the notebook. `req.txt` has the versions used (for example `scikit-learn==1.7.1`, `xgboost==3.0.4`).

**Data.** Download T20 match files in JSON format from [cricsheet.org/downloads](https://cricsheet.org/downloads/) and unzip them into a `data/` folder at the repo root (it is gitignored). The loader reads `data/*.json` and does not recurse into subfolders.

**Train.** Open `Notebooks/train.ipynb` and run all cells with `Notebooks/` as the working directory. If `data/t20_features_full.csv` does not exist, the notebook builds it from the JSON files first. It prints the three models' holdout metrics and writes `matchWinner.pkl`, `label_encoders.pkl` and `scaler.pkl` to `backend/models/`. See the limitation above before overwriting the committed pickles.

**Serve.** From the repo root (the model paths are relative to it):

```bash
uvicorn backend.app.api:app --reload
```

```bash
curl -X POST http://127.0.0.1:8000/predict \
  -H "Content-Type: application/json" \
  -d '{
    "teamA": "India",
    "teamB": "Australia",
    "venue": "Wankhede Stadium",
    "toss_winner": "India",
    "toss_decision": "bat",
    "competition": "ICC Men'\''s T20 World Cup"
  }'
```

All six fields are required strings (`backend/app/schemas.py`). The response has `win_probability_for_teamA` (float) and `predicted_winner_is_teamA` (bool). A value the encoder has not seen is encoded as -1 rather than rejected, so spellings must match Cricsheet's. `GET /` is a health check.

## What's next

- Make `api.py` load the artifacts the notebook now saves, then regenerate and commit them
- Compute real history features at inference instead of hard-coded averages
- Add baselines (toss winner, better recent record) to the results table
- Calibration plot for the predicted probabilities
- Per-match rather than per-delivery player form
- A test that asserts no feature for a match changes when that match's outcome changes
- Match simulator: `simulate_match(teamA, teamB)`
- User-defined teams (for example India vs RCB)
- Add a web interface (Streamlit or Flask)
