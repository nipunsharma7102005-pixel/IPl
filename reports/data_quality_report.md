# IPLytics – Phase 2 Data Quality Report

## 1. Executive Summary

Both raw IPL datasets ([Data/matches.csv](file:///c:/Users/krish/OneDrive/Desktop/IPLytics/Data/matches.csv) and [Data/deliveries.csv](file:///c:/Users/krish/OneDrive/Desktop/IPLytics/Data/deliveries.csv)) were explored, validated against cricket domain rules, and cleaned via [src/data_cleaning.py](file:///c:/Users/krish/OneDrive/Desktop/IPLytics/src/data_cleaning.py). The original raw files remain untouched, and all 636 matches and 150,460 deliveries were preserved without removing valid cricket records.

---

## 2. Final Dataset Dimensions

| Dataset | Raw Dimensions (Rows x Cols) | Cleaned Dimensions (Rows x Cols) | Output File |
| --- | --- | --- | --- |
| Matches | `636 x 18` | `636 x 17` | [Data/cleaned_matches.csv](file:///c:/Users/krish/OneDrive/Desktop/IPLytics/Data/cleaned_matches.csv) |
| Deliveries | `150,460 x 21` | `150,460 x 24` | [Data/cleaned_deliveries.csv](file:///c:/Users/krish/OneDrive/Desktop/IPLytics/Data/cleaned_deliveries.csv) |

- **Matches column change (`18 -> 17`):** Dropped `umpire3` because 100% of its values (636 of 636) were missing.
- **Deliveries column change (`21 -> 24`):** Added 3 cricket validation columns: `is_legal_delivery`, `is_wicket`, and `is_bowler_wicket`.

---

## 3. Missing Values: Before vs. After Cleaning

### 3.1 `matches.csv` -> `cleaned_matches.csv`

| Column | Missing Before | Missing After | Handling & Justification |
| --- | ---: | ---: | --- |
| `city` | 7 | 0 | All 7 rows were played at `Dubai International Cricket Stadium` (2014); imputed `'Dubai'`. |
| `umpire1` | 1 | 0 | Missing metadata in match `id=5`; imputed `'Unknown'` to preserve the match. |
| `umpire2` | 1 | 0 | Missing metadata in match `id=5`; imputed `'Unknown'` to preserve the match. |
| `umpire3` | 636 | Dropped | 100% missing across all 636 matches; column removed. |
| `winner` | 3 | 3 | Intentionally kept as `NaN` for `result == 'no result'` matches (`id` 301, 546, 571) so abandoned matches are not counted as wins. |
| `player_of_match` | 3 | 3 | Intentionally kept as `NaN` for `result == 'no result'` matches (`id` 301, 546, 571) because no award was given. |
| All other 12 columns | 0 | 0 | Complete in raw data. |

### 3.2 `deliveries.csv` -> `cleaned_deliveries.csv`

| Column | Missing Before | Missing After | Handling & Justification |
| --- | ---: | ---: | --- |
| `player_dismissed` | 143,022 | 143,022 | Structural `NaN` on not-out deliveries; kept `NaN` (never replaced with `0`) so wicket counts remain accurate. |
| `dismissal_kind` | 143,022 | 143,022 | Structural `NaN` on not-out deliveries; kept `NaN`. |
| `fielder` | 145,091 | 145,091 | Structural `NaN` on 143,022 not-out balls, 2,067 non-fielder dismissals (`bowled`: 1,382; `lbw`: 455; `caught and bowled`: 211; `hit wicket`: 9; `retired hurt`: 9; `obstructing the field`: 1), and 2 super-over `run out` rows (`match_id=536`). |
| All other 18 raw + 3 new columns | 0 | 0 | Complete and verified. |

---

## 4. Duplicate Records & Ball-Number Wrapping Investigation

| Check | Before Cleaning | After Cleaning | Notes |
| --- | ---: | ---: | --- |
| `matches` exact duplicate rows | 0 | 0 | No duplicate rows. |
| `matches` duplicate `id` | 0 | 0 | All 636 match IDs are unique (`1`–`636`). |
| `deliveries` exact duplicate rows | 1 | 0 | Row indices `52169` and `52178` (`match_id=221, inning=1, over=4`) appeared identical only because `ball` wrapped back to `1` on the 10th ball of the over. |
| `deliveries` duplicate `(match_id, inning, over, ball)` | 9 | 0 | All 9 collisions (`match_id` 16, 83, 102, 210, 221, 336, 367, 467, 534) were genuine 10-ball overs (4 extras + 6 legal balls) where the 10th delivery wrapped from `9` to `1`. Re-sequencing `ball` (`1..N` per over) fixed all 9 rows without deleting valid deliveries. |

---

## 5. Invalid, Inconsistent & Domain Validation Checks

### 5.1 Team & Player Name Consistency
- **Team standardization:** `'Rising Pune Supergiants'` (2016) and `'Rising Pune Supergiant'` (2017) referred to the same franchise; standardized to `'Rising Pune Supergiant'` across `team1`, `team2`, `toss_winner`, `winner`, `batting_team`, and `bowling_team` (combining 5 wins from 2016 and 10 wins from 2017 = 15 total wins).
- **Distinct franchises preserved:** `Deccan Chargers` (2008–2012) vs. `Sunrisers Hyderabad` (2013–2017) and `Pune Warriors` vs. `Rising Pune Supergiant` were kept distinct.
- **Player names:** Checked all player fields (`batsman`, `non_striker`, `bowler`, `player_dismissed`, `fielder`, `player_of_match`) for leading/trailing/double whitespace and case-only duplicates; 0 inconsistencies found.

### 5.2 Referential & Arithmetic Integrity
- **Match ID alignment:** `set(matches["id"]) == set(deliveries["match_id"])` (636 matching IDs, 0 orphan deliveries, 0 matches missing deliveries).
- **Team alignment:** 0 deliveries had a `batting_team` or `bowling_team` outside the corresponding match's `team1`/`team2`.
- **Run arithmetic:** 0 rows violated `extra_runs == wide_runs + bye_runs + legbye_runs + noball_runs + penalty_runs`, and 0 rows violated `total_runs == batsman_runs + extra_runs`. No negative run, over, or ball values exist.
- **Dates & seasons:** 0 unparseable dates; 0 mismatches between `season` and `date` year; normalized `date` to `YYYY-MM-DD`.

### 5.3 Cricket Domain Validation Summary
- **Total deliveries:** `150,460`
  - Legal deliveries (`wide_runs == 0` & `noball_runs == 0`): `145,267`
  - Wides (`wide_runs > 0`): `4,575`
  - No-balls (`noball_runs > 0`): `618`
  - Super-over deliveries (`is_super_over == 1`, across 7 tied matches): `81`
- **Dismissals:** `7,438` total wickets (`143,022` not-out deliveries)
  - Bowler-credited wickets (`caught`: 4,373; `bowled`: 1,382; `lbw`: 455; `stumped`: 243; `caught and bowled`: 211; `hit wicket`: 9): `6,673`
  - Non-bowler dismissals (`run out`: 755; `retired hurt`: 9; `obstructing the field`: 1): `765`

---

## 6. Cleaning Operations Performed

1. Stripped leading/trailing whitespace on string columns in both datasets.
2. Standardized `'Rising Pune Supergiants'` to `'Rising Pune Supergiant'` in both datasets.
3. Normalized `matches.date` to ISO `YYYY-MM-DD`.
4. Imputed 7 missing `city` values at `Dubai International Cricket Stadium` with `'Dubai'`.
5. Dropped the 100%-empty `umpire3` column and imputed `'Unknown'` for the single missing `umpire1`/`umpire2` entry (`id=5`).
6. Re-sequenced `deliveries.ball` within `(match_id, inning, over)` to fix the 9 wrapped 10th-ball records without removing valid deliveries.
7. Added `is_legal_delivery`, `is_wicket`, and `is_bowler_wicket` flags to `cleaned_deliveries.csv` and verified all assertions in `validate_cricket_rules()`.

---

## 7. Dataset Limitations

- **Season coverage:** Includes IPL seasons 2008–2017 (636 matches); seasons 2018 onward are not present.
- **Missing third umpire data:** `umpire3` was completely unpopulated in the source file.
- **Minor fielding metadata gap:** 2 super-over `run out` rows in `match_id=536` (innings 3 and 4) do not record a `fielder`.
- **Renamed stadiums:** Some venues changed names across seasons (e.g., `Subrata Roy Sahara Stadium` -> `Maharashtra Cricket Association Stadium` in Pune; `Punjab Cricket Association Stadium, Mohali` -> `Punjab Cricket Association IS Bindra Stadium, Mohali`). Historical venue names were preserved to maintain match-era fidelity.
- **Super-over accounting:** 81 deliveries occurred in Super Overs (`inning` 3 and 4); EDA player leaderboards explicitly filter `is_super_over == 0` to match official career batting/bowling conventions.
