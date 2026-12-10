# Beyond Goals and Assists: Exploring Soccer Player Contributions

**QST843 Big Data Analytics for Business, Fall 2026, Team 5**

Goals and assists only credit the last one or two touches of an attack. We used **13.7 million StatsBomb events** and **PySpark on Google Cloud** to measure what every player contributes to creating chances, trained **Spark MLlib** models to rate every attack, and credited each player behind the chance. The result is a way to find defenders and midfielders whose value the scoresheet hides.

![Project website](images/website.jpg)

## Contributors

- Allison Kramer
- Athila Koli
- Xiaoyan Wang
- Yiheng Chen
- Michael Lee
- Yashaswini Reddy Vari

## What is in this repository

| File | What it is |
|---|---|
| [`Claude outputs/QST5-Beyond-Goals-and-Assists-Exploring-Soccer-Player-Contributions.ipynb`](Claude%20outputs/QST5-Beyond-Goals-and-Assists-Exploring-Soccer-Player-Contributions.ipynb) | The final project notebook: cleaning, exploratory analysis (Q1–Q8), machine learning (Q9–Q15), conclusions |
| `index.html`, `style.css`, `app.js`, `data.js` | The interactive project website (plain HTML, CSS and JavaScript, deployed on Vercel) |
| `pitch.json`, `players.json` | Website data, exported by the last cell of the notebook so the site always matches the analysis |
| `images/` | Figures used in this README |

## Data

- **Source:** [StatsBomb Open Data](https://github.com/hudl/open-data) (Hudl): event, lineup and match files, used under the StatsBomb Open Data user agreement.
- **Scope:** 19 men's and women's competitions, **3,926 matches**, **9,306 players** and **13,683,580 cleaned events**.
- **Platform:** PySpark 3.5.3 and Spark MLlib on a Google Cloud Dataproc cluster (1 master, 4 workers), with data in Google Cloud Storage and cleaned tables saved as Parquet.

## Approach

1. **Clean** the nested JSON into three Parquet tables (matches, events, player minutes): fix types and coordinates, remove penalty shootouts and pre-2000 matches, add positions and minutes from the lineups.
2. **Explore** (Q1–Q8) what makes a possession dangerous: positions, scoreline, how the attack starts, pressure, passing sequences, who takes part, men's vs. women's football, and team possession.
3. **Model** (Q9–Q14): one row per possession with 30 features from the events **before** any shot. Logistic regression and gradient-boosted trees (GBT) are trained on about 80% of matches and tested on the other 20%, then checked for calibration, feature importance, leakage, errors, and transfer between men's and women's football.
4. **Value players** (Q15): every player in a possession earns the model's predicted shot probability as credit. Credit is added up per 90 minutes and compared with the median of the player's position.

## Highlight from the exploratory analysis

**How an attack starts changes everything.** About 12% of all possessions end in a shot, but the rate depends heavily on how the possession began. Corners (37.2%) and counters (32.6%) are three to four times as dangerous as regular play (10.4%).

![Q3: shot rate by how the possession started](images/eda_q3_how_attacks_start.png)

The counter figure depends partly on how StatsBomb labels possessions: it falls to 8.8% when only possessions with a single play pattern are kept, so we treat it as an upper bound.

## Key results

- **The model works on unseen matches:** GBT reaches a test AUC of **0.921** (logistic regression 0.870) and a PR-AUC of **0.680** against a 0.114 baseline.
- **Its probabilities can be trusted:** after correcting for the training weights they are within 1.5 percentage points of reality. Without its strongest feature it still scores 0.912, and it transfers between men's and women's football (0.911 and 0.929).
- **What drives shots:** getting the ball far up the pitch and carrying it forward each raise the odds of a shot about fourfold; heavy pressure lowers them. Trailing teams do not create more chances, and men's and women's football create chances at the same rate (12.0%).
- **Hidden value:** among 4,588 players with at least 270 minutes, defenders and midfielders such as **Irene Paredes, Alex Greenwood, Jorginho and Ingrid Engen** earn far more credit than their position's median while producing few goals or assists.

## Interactive website

The website tells the story for a non-technical audience: an animated attack showing who the scoresheet misses, how the model works, the key findings, and FIFA-style cards for the hidden gems.

![Hidden gems player cards](images/website_cards.jpg)

## Acknowledgements

Data provided by [StatsBomb](https://statsbomb.com/) through its free Open Data programme. Generative AI use is described in the AI disclosure at the end of the notebook.
