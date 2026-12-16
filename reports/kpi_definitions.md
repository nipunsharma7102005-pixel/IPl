# IPLytics – Cricket KPI Definitions & Analytical Methodology

This document defines every batting, bowling, ranking, season-wise, and player-comparison metric produced by [src/analytics.py](file:///c:/Users/krish/OneDrive/Desktop/IPLytics/src/analytics.py) from [Data/cleaned_matches.csv](file:///c:/Users/krish/OneDrive/Desktop/IPLytics/Data/cleaned_matches.csv) and [Data/cleaned_deliveries.csv](file:///c:/Users/krish/OneDrive/Desktop/IPLytics/Data/cleaned_deliveries.csv).

---

## 1. Global Scope & Assumptions

1. **Regular innings (`is_super_over == 0`):** Per official IPL statistical conventions, the 81 Super Over deliveries (`inning` 3 and 4 across 7 tied matches) are excluded from career and season-level player batting/bowling metrics. Season team-run totals in [Data/season_stats.csv](file:///c:/Users/krish/OneDrive/Desktop/IPLytics/Data/season_stats.csv) provide both `season_total_runs` (regular innings) and `season_total_runs_incl_super_over` (all deliveries).
2. **Division-by-zero handling:** Ratio metrics (`batting_average`, `strike_rate`, `economy`, `bowling_average`, `bowling_strike_rate`) safely return `NaN` (blank in CSV) whenever their denominator is `0` (e.g., 0 dismissals, 0 balls faced, 0 legal balls bowled, or 0 wickets). No `inf` values or artificial zero substitutions are produced.
3. **Rounding:** Rate metrics are rounded to 2 decimal places (`round(2)`).

---

## 2. Batting KPIs ([Data/batting_stats.csv](file:///c:/Users/krish/OneDrive/Desktop/IPLytics/Data/batting_stats.csv))

| KPI | Column(s) | Cricket Formula & Rules |
| --- | --- | --- |
| **Matches Batted** | `matches_batted` | Count of distinct `match_id` where the player appeared as either `batsman` (striker) or `non_striker`. |
| **Total Innings** | `innings` | Count of distinct `(match_id, inning)` pairs where the player appeared as `batsman` or `non_striker`. Including `non_striker` ensures players dismissed without facing a ball (35 non-striker run-outs) are counted properly so `not_outs >= 0` always holds. |
| **Dismissals** | `dismissals` | Count of deliveries where `player_dismissed == player` and `dismissal_kind != 'retired hurt'`. Under Cricket Law 25.4, `retired hurt` (9 occurrences) counts as **Not Out**. |
| **Not-Out Innings** | `not_outs` | `innings - dismissals`. |
| **Total Runs** | `total_runs` | Sum of `batsman_runs` where `batsman == player` (excludes all extras: wides, no-balls, byes, leg-byes, penalty runs). |
| **Balls Faced** | `balls_faced` | Count of deliveries where `batsman == player` and `wide_runs == 0`. Wides are excluded; no-balls faced by the batter (`noball_runs > 0`) are included per official cricket rules. |
| **Batting Average** | `batting_average` | `total_runs / dismissals` if `dismissals > 0`, else `NaN`. |
| **Strike Rate** | `strike_rate` | `(total_runs / balls_faced) * 100` if `balls_faced > 0`, else `NaN`. |
| **Fours & Sixes** | `fours`, `sixes` | Count of deliveries where `batsman == player` and `batsman_runs == 4` or `batsman_runs == 6`. |
| **Fifties & Hundreds** | `fifties`, `hundreds` | Count of individual innings with `50 <= inning_runs <= 99` and `inning_runs >= 100`. |
| **Highest Score** | `highest_score`, `highest_score_not_out`, `highest_score_display` | Maximum `batsman_runs` in a single `(match_id, inning)`. `highest_score_display` appends `*` when the player was not dismissed in that inning (e.g., `100*` for SK Raina, `175*` vs `175` for CH Gayle). |

---

## 3. Bowling KPIs ([Data/bowling_stats.csv](file:///c:/Users/krish/OneDrive/Desktop/IPLytics/Data/bowling_stats.csv))

| KPI | Column(s) | Cricket Formula & Rules |
| --- | --- | --- |
| **Matches / Innings Bowled** | `matches_bowled`, `innings` | Distinct `match_id` and distinct `(match_id, inning)` where `bowler == player`. |
| **Total Wickets** | `wickets` | Count of deliveries where `is_bowler_wicket == True` (`caught`, `bowled`, `lbw`, `stumped`, `caught and bowled`, `hit wicket`). Excludes `run out`, `retired hurt`, and `obstructing the field`. |
| **Runs Conceded** | `runs_conceded` | Sum of `batsman_runs + wide_runs + noball_runs`. Excludes `bye_runs`, `legbye_runs`, and `penalty_runs` (team extras not charged to the bowler). |
| **Legal Balls Bowled** | `legal_balls` | Count of deliveries where `wide_runs == 0` and `noball_runs == 0` (`is_legal_delivery == True`). |
| **Overs Bowled** | `overs_bowled`, `overs_cricket` | `overs_bowled = round(legal_balls / 6.0, 2)` (true decimal overs used for economy rate and filtering). `overs_cricket` displays standard base-6 cricket notation (`"{legal_balls // 6}.{legal_balls % 6}"`, e.g., `426.2`). |
| **Economy Rate** | `economy` | `runs_conceded / (legal_balls / 6.0)` if `legal_balls > 0`, else `NaN`. |
| **Bowling Average** | `bowling_average` | `runs_conceded / wickets` if `wickets > 0`, else `NaN`. |
| **Bowling Strike Rate** | `bowling_strike_rate` | `legal_balls / wickets` if `wickets > 0`, else `NaN`. |
| **Best Bowling Figures** | `best_bowling_wickets`, `best_bowling_runs`, `best_bowling_figures` | Best single-inning spell ranked by highest `inning_wickets` first, then lowest `inning_runs` conceded (formatted `"wickets/runs"`, e.g., `5/13`). |

---

## 4. Player Rankings ([Data/player_rankings.csv](file:///c:/Users/krish/OneDrive/Desktop/IPLytics/Data/player_rankings.csv))

All 5 leaderboards use `DENSE_RANK` (`rank(method="dense")`) so tied players share the same rank without skipping subsequent rank numbers (for example, `CH Gayle` and `RR Pant` tie at rank `5` in Strike Rate at `151.21`, followed by `AB de Villiers` at rank `6`).

| Ranking Category | Sort Order | Qualification Filter |
| --- | --- | --- |
| **Top 10 Run Scorers** | `runs` descending | All batsmen (regular innings) |
| **Top 10 Wicket Takers** | `wickets` descending | All bowlers (bowler-credited wickets, regular innings) |
| **Top 10 Batting Averages** | `batting_average` descending | `innings >= 20` and `dismissals >= 1` (`137` qualifying players) |
| **Top 10 Strike Rates** | `strike_rate` descending | `balls_faced >= 300` (`112` qualifying players) |
| **Top 10 Economical Bowlers** | `economy` ascending | `overs_bowled >= 50.0` (`300` legal balls; `124` qualifying bowlers) |

---

## 5. Season-Wise & Comparison Datasets

- **[Data/season_stats.csv](file:///c:/Users/krish/OneDrive/Desktop/IPLytics/Data/season_stats.csv)** (`1,702` rows × `29` columns): Granular `(season, player)` table containing per-season batting and bowling KPIs, `season_batting_rank`, `season_bowling_rank`, boolean flags `is_top_batsman` (Orange Cap leader) and `is_top_bowler` (Purple Cap leader), plus season aggregates (`season_matches`, `season_total_runs`, `season_total_runs_incl_super_over`, `season_total_wickets`, `season_bowler_wickets`).
- **[Data/player_comparison.csv](file:///c:/Users/krish/OneDrive/Desktop/IPLytics/Data/player_comparison.csv)** (`495` rows × `20` columns): Outer join of all batters (`465`) and bowlers (`356`) on `player`, enabling head-to-head comparison of any two players across `runs`, `batting_average`, `strike_rate`, `fours`, `sixes`, `wickets`, `economy`, and supporting metrics.
