# Beyond Goals and Assists: Exploring Soccer Player Contributions

**QST843 Big Data Analytics for Business, Fall 2026, Team 5**

**Live website:** https://beyond-goals-and-assists.vercel.app

Goals and assists only credit the last one or two touches of an attack, so defenders and midfielders who start and build chances go unnoticed. We used **13.7 million StatsBomb events** and **PySpark on Google Cloud Dataproc** to study what makes an attack dangerous, trained **Spark MLlib** models to predict whether a possession ends in a shot, and gave credit to every player who took part. The result is a way to find players whose value the scoresheet hides.

![Where the attack starts decides how often it ends in a shot](images/eda_pitch_shot_rate.png)

## Contributors

- Allison Kramer
- Athila Koli
- Xiaoyan Wang
- Yiheng Chen
- Michael Lee
- Yashaswini Reddy Vari

## Notebook

[`QST5-Beyond-Goals-and-Assists-Exploring-Soccer-Player-Contributions.ipynb`](Claude%20outputs/QST5-Beyond-Goals-and-Assists-Exploring-Soccer-Player-Contributions.ipynb)

It follows the course template: executive summary, proposal, data cleaning, exploratory analysis (Q1–Q8), machine learning (Q9–Q15), conclusions and recommendations, and the AI disclosure.

## Data

- **Source:** [StatsBomb Open Data](https://github.com/hudl/open-data): event, lineup and match files, used under the StatsBomb Open Data user agreement.
- **Scope:** 19 men's and women's competitions, **3,926 matches**, **9,306 players** and **13,683,580 cleaned events**, grouped into **740,488 possessions**.
- **Platform:** PySpark 3.5.3 and Spark MLlib on a Google Cloud Dataproc cluster (1 master, 4 workers), with raw data in Google Cloud Storage and cleaned tables saved as Parquet.

## Approach

1. **Clean.** Turn the nested JSON into three Parquet tables (matches, events, player minutes): fix types and coordinates, drop penalty shootouts and pre-2000 matches, and add each player's position and minutes from the lineups.
2. **Explore (Q1–Q8).** What makes a possession dangerous: where and how it starts, the scoreline, pressure, passing sequences, who takes part, men's vs. women's football, and team possession.
3. **Model (Q9–Q14).** One row per possession with 30 features built only from the events **before** any shot. Logistic regression (5-fold cross-validation) and gradient-boosted trees are trained on about 80% of matches and tested on the other 20%, then checked for calibration, feature importance, leakage, errors, and transfer between men's and women's football.
4. **Value players (Q15).** Every player in a possession earns the model's shot probability as credit. Credit is added up per 90 minutes and compared with the median for the player's position.

## Exploratory analysis

**Where an attack starts matters most.** The pitch above shows the share of possessions that end in a shot for each 10×10-yard zone where the possession began (the team attacks to the right). Overall 11.4% of attacks end in a shot. Winning the ball in the opponent's half raises that to 25–40%, and near the penalty box to almost 60%, while attacks that start in a team's own third end in a shot only 4–11% of the time.

**How an attack starts matters too.** Corners (37.2%) and counters (32.6%) are three to four times as dangerous as regular play (10.4%).

![Q3: shot rate by how the possession started](images/eda_q3_how_attacks_start.png)

The counter figure depends partly on how StatsBomb labels possessions. It falls to 8.8% when only possessions with a single play pattern are kept, so we treat it as an upper bound.

Other findings from Q1–Q8: heavy pressure lowers the chance of a shot, trailing teams do not create more chances, and men's and women's football create chances at the same rate (12.0%).

## Machine learning results

- **The model works on unseen matches:** gradient-boosted trees reach a test AUC of **0.921** (logistic regression 0.870) and a PR-AUC of **0.680** against a 0.114 baseline. We report AUC rather than accuracy because only about 1 in 9 possessions ends in a shot, so a model that always says "no shot" would already be 89% accurate.
- **Its probabilities can be trusted:** after correcting for the training weights, they are within 1.5 percentage points of reality.
- **It is not leaning on one shortcut:** without its strongest feature it still scores 0.912.
- **It transfers between men's and women's football** (AUC 0.911 and 0.929).
- **What drives shots:** getting the ball far up the pitch and carrying it forward each raise the odds of a shot about fourfold.
- **Hidden value:** among 4,588 players with at least 270 minutes, defenders and midfielders such as **Irene Paredes, Alex Greenwood, Jorginho and Ingrid Engen** earn far more credit than their position's median while producing few goals or assists.

## Conclusion

Chance creation can be measured for every player, not only scorers and assisters. Clubs can use this credit to scout undervalued defenders and midfielders, judge build-up play, and focus training on winning the ball higher up the pitch.

## Acknowledgements

Data provided by [StatsBomb](https://statsbomb.com/) through its free Open Data programme. Generative AI use is described in the AI disclosure at the end of the notebook.
