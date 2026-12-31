# Model scoreboard (live, blind) and transfer ledger

Purpose: rate each predictor on real gameweeks so future transfers can be weighed by which model has
earned trust. **Append to this page every GW** (see "Recording"). Metric definitions: [glossary.md](glossary.md).
Numbers come from `fpl blind-score --all` on the frozen `data/processed/blind_gw<N>.json` files
(freeze recipe: [running-predictions.md](running-predictions.md) step 6).

## 1. Scoreboard: fresh squad, captured fraction (achieved / hindsight ceiling)
"Fresh" = the predictor's own best 15 from scratch; the hindsight ceiling is the best squad on actuals.

| GW | ceiling | rolling_mean_5 | fpl_ep | lgbm | lgbm_xp(ep) |
|---|---|---|---|---|---|
| 8 | 145 | 47 = 0.324 | 88 = 0.607 | n/a (not frozen) | n/a (not in file; earlier run 0.828 was a different computation) |
| 9 | 130 | 58 = 0.446 | 72 = 0.554 | n/a (not frozen) | 59 = 0.454 |
| 10 | 148 | 81 = 0.547 | 69 = 0.466 | n/a (not frozen) | 59 = 0.399 |
| 11 | 154 | 27 = 0.175 | 55 = 0.357 | 40 = 0.260 | 58 = 0.377 |
| 12 | 165 | 52 = 0.315 | 61 = 0.370 | 54 = 0.327 | 45 = 0.273 |
| 13 | 132 | 48 = 0.364 | 46 = 0.348 | **76 = 0.576** | 32 = 0.242 |
| 14 | 157 | 39 = 0.248 | 38 = 0.242 | 57 = 0.363 | **68 = 0.433** |
| 15 | 157 | 47 = 0.299 | 47 = 0.299 | **50 = 0.318** | 39 = 0.248 |
| 16 | 162 | 60 = 0.370 | **64 = 0.395** | 53 = 0.327 | 34 = 0.210 |
| 17 | 147 | **50 = 0.340** | 39 = 0.265 | 42 = 0.286 | 32 = 0.218 |
| 18 | 163 | 43 = 0.264 | 43 = 0.264 | **73 = 0.448** | 64 = 0.393 |
| **Mean** | | 0.336 (n=11) | 0.379 (n=11) | 0.363 (n=8) | 0.325 (n=10) |

Same GWs only (GW9-18): rolling_mean_5 0.337, fpl_ep 0.356, lgbm_xp(ep) 0.325. GW11-18 (all four):
rolling_mean_5 0.297, fpl_ep 0.318, **lgbm 0.363**, lgbm_xp(ep) 0.299.
GW18: `lgbm` best fresh (73; captain Ødegaard 4); `lgbm_xp` 64 (captain Longstaff 11). rm5 / `fpl_ep` both 43, captain Haaland (2).
Best captain on the user's squad was Rogers (16); Wirtz 16, Barnes 15, Thiago 15 among the top scorers.
GW17: low week again (ceiling 147). rm5 best fresh (50); rm5 / `fpl_ep` captained Barnes (2), `lgbm` B.Fernandes (6), `lgbm_xp`
Wirtz (1, 19 min). Best captain on the user's squad was Haaland (12).
GW16: `fpl_ep` best fresh (64; Barnes 18, Haaland 13, O.Dango 7, Wirtz (C) 6). `lgbm` 53 (Haaland 13, Silva 10, Groß 8;
captain Gibbs-White 2). `lgbm_xp` 34 (captain Wirtz 6; nine starters on 0-3, Kayode 0). Top scorers: Barnes 18 (pred rm5 /
`fpl_ep` 7.2, `lgbm` 3.1, `lgbm_xp` 5.7), Gomez 16 (3.0-4.4), Alysson 15 (`lgbm` 2.3), Gakpo 15 (0.6-2.9), B.Fernandes 15 (3.0-5.2).
GW15: low-scoring week for every fresh XI (39-50 of 157). `lgbm` best (50; Groß 10, Hall 9, Haaland (C) 6). Three models
captained Wirtz (3), `fpl_ep` Barnes (3). Top scorers again predicted low: N.Jackson 20 (pred 1.8-3.6), Ødegaard 15
(2.5-4.2), Ndoye 13 (0.6-1.4), Fernandez-Pardo 13 (0.2-1.0), Mateta 13 (2.3-5.0); Alysson 13 was in rm5's XI.
GW14: `lgbm_xp` best fresh (68; B.Fernandes 16, Vuskovic 9, Roefs 9, Barry 8, Alysson (C, 45 min) 6). `lgbm` 57
(B.Fernandes 16, Dewsbury-Hall 10, Rudoni 8; captain Gibbs-White 3). `rolling_mean_5` / `fpl_ep` captained Wirtz (2);
`rolling_mean_5` started the suspended McBurnie (0). Top scorers predicted low again: Caicedo 16 (pred 2.0-2.8),
Cunha 14 (2.0-3.3), Hume 14 (2.2-4.3), Mateta 13 (1.0-1.9); B.Fernandes 16 was predicted 3.8-6.5.
GW13: `lgbm` best fresh squad so far (76; Barnes 15, Wirtz (C) 10, Hill 8, Haaland 8, Gibbs-White 8, McBurnie 6).
`rolling_mean_5` / `fpl_ep` captained McBurnie (6), `lgbm_xp` Barry (5). Top scorers mostly predicted low:
Thomas-Asante 13 (pred 1.6-2.0), Enzo 11 (2.6-3.0), F.Kadıoğlu 10 (0.6-1.0).
GW11 was a low-predictability week: top scorers were mostly predicted 1-3 pts (Lewis-Potter 16, Okafor 15,
Williams-Barnett 13, Ngumoha 13); every fresh XI started Gabriel (1) and N.Jackson (2, captain for two models).
`lgbm` is frozen from GW11 on (`blind-pick --model`, fixed 2026-11-09); GW8-10 cannot be backfilled blind.

## 2. Scoreboard: the user's squad (`entry`), captured fraction
The predictor picks XI + captain from the user's actual squad. Only exists when the squad was stored
at freeze time. The frozen `manual` key is scored by `blind-score` as predictor `manual`.

| GW | rolling_mean_5 | fpl_ep | lgbm | lgbm_xp(ep) |
|---|---|---|---|---|
| 8 | 69 / 78 = 0.885 | 72 / 78 = 0.923 | n/a | n/a |
| 9 | 69 / 88 = 0.784 | 69 / 88 = 0.784 | n/a | 78 / 88 = 0.886 |
| 10 | none (file held the GW9 squad) | none | n/a | none |
| 11 | 37 / 54 = 0.685 | 38 / 54 = 0.704 | 44 / 54 = 0.815 | 46 / 54 = 0.852 |
| 12 | 62 / 81 = 0.765 | 61 / 81 = 0.753 | 64 / 81 = 0.790 | 63 / 81 = 0.778 |
| 13 | 46 / 50 = 0.920 | 47 / 50 = 0.940 | 47 / 50 = 0.940 | 37 / 50 = 0.740 |
| 14 | 43 / 57 = 0.754 | 43 / 57 = 0.754 | 44 / 57 = 0.772 | 45 / 57 = 0.789 |
| 15 | 45 / 65 = 0.692 | 45 / 65 = 0.692 | **56 / 65 = 0.862** | 45 / 65 = 0.692 |
| 16 | **75 / 88 = 0.852** | **75 / 88 = 0.852** | 62 / 88 = 0.705 | 66 / 88 = 0.750 |
| 17 | 40 / 51 = 0.784 | 40 / 51 = 0.784 | **41 / 51 = 0.804** | 36 / 51 = 0.706 |
| 18 | **80 / 96 = 0.833** | 72 / 96 = 0.750 | 73 / 96 = 0.760 | 64 / 96 = 0.667 |
| Mean GW11-18 | 0.786 | 0.779 | **0.806** | 0.747 |

GW18 (`squad` rows): rm5 and the user both scored 80 (captain Haaland 2). `lgbm` captained Barnes (15) but benched Wirtz (16; 19 min in
GW17) (73); its pool pick Rogers scored 16, the hindsight best (`squad-cp` 74). User gap 16: captain Haaland 2 vs Rogers 16 (+14), +2 from the XI choice.
Captain record on the user's squad GW11-18: `lgbm` 49, `fpl_ep` 33, user 42, hindsight 98. GW10-18 `squad` / `squad-cp` captain pts:
`lgbm` 49 / 56 (n=8), `fpl_ep` 41 / 32, rm5 35 / 41, `lgbm_xp` 28 / 32 (hindsight 108; user 44).

GW17 (`squad` rows from `blind-score`): every model's own captain lost to the user's. rm5 / `fpl_ep` / `lgbm` captained Barnes (2),
`lgbm_xp` Wirtz (1); with the captain pool (`squad-cp`) rm5 / `fpl_ep` pick Haaland (50 / 51), `lgbm` Rogers (5; 44). **The user's
team (Haaland C, advised against `lgbm`'s pool pick Rogers) scored the hindsight ceiling: 51 / 51 = 1.000.**
Captain record on the user's squad GW11-17: `lgbm` 34, `fpl_ep` 31, user 40, hindsight 82. GW10-17 `squad` / `squad-cp` captain
pts: `lgbm` 34 / 40 (n=7), `fpl_ep` 39 / 30, rm5 33 / 39, `lgbm_xp` 22 / 26 (hindsight 92; user 42).

GW16 `entry` row by hand (real GW16 15). `lgbm` captained Gibbs-White (2; pred 5.9) and benched Calvert-Lewin (11; pred 3.0)
for Evanilson (2); the user played exactly this XI and captain (62). rm5 / `fpl_ep` captained Wirtz (6; tie with Barnes at 7.2,
tie broken to Wirtz) and started Calvert-Lewin; `lgbm_xp` captained Wirtz and benched Calvert-Lewin. Hindsight 88: captain
Barnes (18; `lgbm` had him at 3.1, the lowest of its outfield starters), start Calvert-Lewin, bench Kayode (0).
Captain record on the user's squad GW11-16 (actual captain points, not doubled): `lgbm` 32, `fpl_ep` 29, user 28, hindsight 70.
From 2026-12-22 `blind-score` prints these rows itself (`squad`, and `squad-cp` with the top-10-owned captain pool; GW11-16
`squad` rows equal the hand-made ones). GW10-16 captain pts `squad` / `squad-cp`: `lgbm` 32 / 35 (n=6), `fpl_ep` 37 / 18,
rm5 31 / 27, `lgbm_xp` 21 / 25 (n=7; hindsight 80; user 30).
Every model loses ~40 pts of captain value over six GWs; none has shown any captaincy skill yet.

GW15 `entry` row by hand (real GW15 15). `lgbm` captained Haaland (6) and started Rogers (10); the other three captained
Wirtz (3) and benched Rogers. Hindsight best captain: Rogers (10). `lgbm` beat the user (50) on the same 15 by 6.

GW14 `entry` row by hand (real GW14 15). Captains: Wirtz (2) for three models, Gibbs-White (3) for `lgbm`; hindsight
best Calvert-Lewin (13). The user (47, captain Haaland 6) beat every model on the same 15.

GW13 `entry` row by hand (real GW13 15). Captain Wirtz (10, the hindsight best) for three models, Konsa (0) for
`lgbm_xp`. All four bench Calafiori (0).

GW12 `entry` row also by hand (same method, real GW12 15). Captains: Wirtz (7) for `fpl_ep` / `lgbm_xp`,
Haaland (9) for `lgbm`, Konsa (1) for `rolling_mean_5`. Hindsight best captain: Tavernier (10).

GW11 `entry` row computed by hand (not in the frozen file: the squad was not stored at freeze time):
`pick_lineup` on each predictor's frozen GW11 predictions over the user's real 15. Captains: Konsa (1) for
three models, Palmer (2) for `lgbm`.

The user's real team is scored by `blind-score` as predictor `manual` (hand-added key in the frozen
file): GW10 48 / 71 = 0.676, GW11 44 / 54 = 0.815, GW12 62 / 81 = 0.765, GW13 45 / 50 = 0.900, GW14 47 / 57 = 0.825, GW15 50 / 65 = 0.769, GW16 62 / 88 = 0.705, GW17 51 / 51 = 1.000, GW18 80 / 96 = 0.833 (mean 0.810, n=9) (best XI + captain from the same 15, no auto-subs).
GW16 gap (26): captain Gibbs-White 2 vs Barnes 18 (+16), Calvert-Lewin 11 benched for Evanilson 2 (+9), Kayode 0 started.
GW15 gap (15): Rogers 10 benched (started Tavernier / Evanilson / Calvert-Lewin 2 each), captain Wirtz 3 vs Rogers 10.
GW14 gap (10): captain Haaland 6 vs Calvert-Lewin 13 (+7); Konsa 3 / Gomez 3 benched for Hill 1 / Calafiori 2.
GW11 hindsight: Calvert-Lewin (9) as captain instead of Haaland (2) was the main gap (+7). Use it to see how much
lineup / captain choice cost, independent of which model was followed.

User's real points: GW8 63, GW9 77, GW10 48 (18 on the bench: Muharemović 10, Gomez 9, Davis -1), GW11 44
(6 on the bench; overall rank 1.93m -> 1.61m), GW12 62 (captain Wirtz 7 x2; 19 on the bench: Davis 9,
Muharemović 8, Gomez 2; overall rank 1.61m -> 1.23m), GW13 46 (captain Haaland 8 x2, Wirtz 10 was vice; 3 on the
bench; overall rank 1.23m -> 1.30m), GW14 47 (captain Haaland 6 x2; 8 on the bench: Konsa 3, Gomez 3, Van Hecke 2;
overall rank 1.30m -> 1.35m), GW15 50 (captain Wirtz 3 x2; 10 on the bench: Rogers 10; overall rank 1.35m -> 1.77m), GW16 62 (captain Gibbs-White 2 x2; 12 on the bench: Calvert-Lewin 11, Konsa 1;
overall rank 1.77m -> 2.41m: 62 was below a high GW16 average), GW17 51 (captain Haaland 12 x2; 2 on the bench; overall rank
2.41m -> 2.89m), GW18 80 (captain Haaland 2 x2; 4 on the bench; overall rank 2.89m -> 2.25m).

## 3. Per-player accuracy (players predicted >= 1.0 pts; MAE and Spearman vs actual)
Printed by `fpl blind-score` since 2026-11-09 (`fpl.live.blind_accuracy`).

| GW | metric | rolling_mean_5 | fpl_ep | lgbm | lgbm_xp(ep) |
|---|---|---|---|---|---|
| 8 | n / MAE / Spearman | 282 / 2.42 / 0.206 | 230 / 2.22 / 0.210 | n/a | n/a |
| 9 | n / MAE / Spearman | 288 / 2.00 / 0.423 | 273 / 1.95 / 0.384 | n/a | 254 / 1.80 / 0.400 |
| 10 | n / MAE / Spearman | 299 / 2.13 / 0.327 | 279 / 2.22 / 0.317 | n/a | 268 / 2.18 / 0.245 |
| 11 | n / MAE / Spearman | 298 / 2.37 / 0.266 | 271 / 2.43 / 0.281 | 307 / 2.12 / 0.328 | 263 / 2.22 / 0.318 |
| 12 | n / MAE / Spearman | 294 / 2.31 / 0.332 | 276 / 2.30 / 0.304 | 313 / 2.06 / 0.348 | 258 / 2.12 / 0.258 |
| 13 | n / MAE / Spearman | 294 / 2.17 / 0.196 | 262 / 2.28 / 0.132 | 299 / 1.86 / 0.227 | 251 / 1.99 / 0.125 |
| 14 | n / MAE / Spearman | 296 / 2.33 / 0.286 | 277 / 2.39 / 0.243 | 312 / 2.10 / 0.252 | 272 / 2.09 / 0.291 |
| 15 | n / MAE / Spearman | 295 / 2.39 / 0.348 | 276 / 2.41 / 0.311 | 309 / 2.20 / 0.327 | 269 / 2.44 / 0.237 |
| 16 | n / MAE / Spearman | 301 / 2.21 / 0.347 | 285 / 2.18 / 0.363 | **318 / 2.05 / 0.429** | 269 / 2.32 / 0.253 |
| 17 | n / MAE / Spearman | 297 / 2.31 / 0.180 | 276 / 2.29 / 0.195 | **297 / 2.11 / 0.302** | 268 / 2.29 / 0.138 |
| 18 | n / MAE / Spearman | 292 / 2.49 / 0.158 | 281 / 2.41 / 0.198 | **301 / 2.10 / 0.353** | 270 / 2.38 / 0.127 |
| Mean GW11-18 | MAE / Spearman | 2.32 / 0.264 | 2.34 / 0.253 | **2.08 / 0.321** | 2.23 / 0.218 |

MAE and Spearman are within noise of each other on every GW so far; `lgbm_xp(ep)` had the best MAE in
GW9 and the worst Spearman in GW10. GW11 (first live `lgbm`): `lgbm` best on both MAE and Spearman, yet
its fresh squad was the second worst (40): per-player accuracy and squad captured fraction disagree.
GW12: `lgbm` best on both again (MAE 2.06, Spearman 0.348), fresh squad second (54).
GW13: `lgbm` best on both for the third GW running (MAE 1.86, Spearman 0.227; every model's Spearman low) and
best fresh squad (76).
GW14: `lgbm`'s streak ends: `lgbm_xp` best Spearman (0.291) and MAE tied with `lgbm` (2.09 vs 2.10); `lgbm_xp` also
best fresh (68). `lgbm` has beaten `fpl_ep` on MAE in all four live GWs (by 0.22-0.42).
GW15: `lgbm` best MAE again (2.20, all five live GWs now best or tied); `rolling_mean_5` best Spearman (0.348); `lgbm_xp`
worst on both (2.44 / 0.237).
GW16: `lgbm` best on both by a margin (MAE 2.05, Spearman 0.429, the best live Spearman by any model), yet its captain and bench
calls on the user's squad were the worst of the four (62 vs 75). Good ranking over ~300 players does not imply good calls
between the top 3-4 of one squad: `lgbm`'s squad predictions span only 3.0-5.9, so the captain pick is close to a coin flip.
GW17: `lgbm` best on both for the second GW running (MAE 2.11, Spearman 0.302 vs 0.14-0.20 for the others); best MAE in all
seven live GWs.
GW18: `lgbm` best on both for the third GW running (MAE 2.10, Spearman 0.353 vs 0.13-0.20); best MAE in all eight live GWs.

## 4. Transfer ledger: which model proposed what, and what happened
Record each real transfer and the plan lines of every model at decision time, then fill "realised" once
the horizon is over (compare the transfer's player points with the sold player's, not with the model total).

| GW | Real transfer | Proposed by | Predicted gain (horizon) | Realised |
|---|---|---|---|---|
| 10 | Gibbs-White -> Mbeumo | `lgbm` (+5.0 over GW10-12; `fpl_ep` did not propose it) | +5.0 over GW10-12 (Mbeumo 15.4 vs Gibbs-White 9.6) | GW10: Mbeumo 2, Gibbs-White 5 (-3). GW11: Mbeumo 1 (21 min), Gibbs-White 2 (-1). GW12: Mbeumo 1 (45 min; already sold), Gibbs-White 13. **Final GW10-12: 4 vs 20 = -16** |
| 11 | **None** (user kept Calvert-Lewin, rolled the free transfer; counterfactual: Calvert-Lewin -> N.Jackson) | `lgbm` +5.9, `fpl_ep` +20.0, `rolling_mean_5` +18.4 (all best 1-transfer); `lgbm_xp` proposed Rogers -> Neto instead | +5.9 (`lgbm`) over GW11-14 if made | GW11: Calvert-Lewin 9, N.Jackson 2: holding gained +7. GW12: 7 vs 2 (+5). GW13: 2 vs 2 (0). GW14: 13 vs 1 (+12). **Final GW11-14: 31 vs 7 = +24 for holding** (`fpl_ep` / rm5 predicted +20.0 / +18.4 the other way) |
| 12 | **Raya -> A.Becker, Mbeumo -> Wirtz** (both free, made 2026-11-27; bank ~2.5m) | Hybrid of `lgbm` (keeper: Raya shoulder 50%) and the `ep` models (Wirtz); cross-scored on snapshot 19: `lgbm` +7.5, `fpl_ep` +37.6, `rolling_mean_5` +14.0, `lgbm_xp` +33.3. Rejected: `lgbm`'s Raya + Calafiori -> A.Becker + Gabriel (+10.5, ~0.2m short), Palmer -> B.Fernandes, Mbeumo -> Groß | +7.5 (`lgbm`) over GW12-15 | GW12: A.Becker 3 vs Raya 2 (+1); Wirtz 7 (captained, 14) vs Mbeumo 1 (45 min) (+6 before captaincy). GW13: A.Becker 2 vs Raya 2 (0); Wirtz 10 vs Mbeumo 4 (+6). GW14: A.Becker 3 vs Raya 3 (0); Wirtz 2 vs Mbeumo 2 (0). GW15: A.Becker 6 vs Raya 2 (+4); Wirtz 3 vs Mbeumo 6 (-3). **Final GW12-15: A.Becker 14 vs Raya 9 (+5), Wirtz 22 vs Mbeumo 13 (+9) = +14** before captaincy (predicted +7.5 `lgbm`, +37.6 `fpl_ep`) |
| 13 | **Davis -> Hill** (free, made 2026-11-30; bank 2.5 -> 0.8) | Positive under all four on snapshot 21: +4.5 / +16.4 / +16.0 / +5.2 (lgbm / fpl_ep / rm5 / lgbm_xp); not the top line of any single model | +4.5 (`lgbm`) over GW13-16 | GW13: Hill 8 vs Davis 1 (+7). GW14: 1 vs 1 (0). GW15: 8 vs 1 (+7). GW16: 5 vs 1 (19 min) (+4). **Final GW13-16: Hill 22 vs Davis 4 = +18** (predicted +4.5 `lgbm`, +16.4 `fpl_ep`) |
| 14 | **Palmer -> Gibbs-White** (free, made 2026-12-04; bank 0.8 -> 2.4) | Positive under all four on snapshot 24: +7.0 / +16.8 / +8.0 / +7.0 (lgbm / fpl_ep / rm5 / lgbm_xp); best minimum | +7.0 (`lgbm`) over GW14-17 | GW14: Gibbs-White 3 vs Palmer 5 (82 min) (-2). Counterfactual Barnes 2 (Gibbs-White +1). GW15: Gibbs-White 2 vs Palmer 7 (-5). GW16: Gibbs-White 2 (captained, 4) vs Palmer 0 (0 min) (+2). GW17: 2 vs 6 (-4). **Final GW14-17: Gibbs-White 9 vs Palmer 18 = -9** (predicted +7.0 `lgbm`) |
| 15 | **Gomez -> Barnes** (free, made 2026-12-11; bank 2.4 -> 1.0) | `fpl_ep`'s best single; positive under all four with real selling prices on snapshot 26: +3.7 / +20.8 / +12.0 / +8.3 (lgbm / fpl_ep / rm5 / lgbm_xp); best minimum. Rejected: Cunha, Groß, De Cuyper, Vuskovic routes (all below it under every model) | +3.7 (`lgbm`) over GW15-18 | GW15: Barnes 3 (75 min) vs Gomez 11 (-8). GW16: Barnes 18 vs Gomez 16 (2 min, 16 pts) (+2). GW17: 2 vs 2 (0). GW18: Barnes 15 vs Gomez 3 (+12). **Final GW15-18: Barnes 38 vs Gomez 32 = +6** (predicted +3.7 `lgbm`, +20.8 `fpl_ep`) |
| 16 | **Van Hecke -> Kayode** (free, chosen 2026-12-17; bank 1.0 -> 1.6) | Best minimum under all four on snapshots 31-32: +3.3 / +11.2 / +8.8 / +10.9 (lgbm / fpl_ep / rm5 / lgbm_xp); not the top single of any model. Van Hecke `d` 75%, FDR 4 3 4 5. Rejected: Tavernier -> Neto (`lgbm` +7.3, `lgbm_xp` -12.3), N.Jackson and Manzambi routes, every -4 pair (none beats it under all four) | +3.3 (`lgbm`) over GW16-19 | GW16: Kayode 0 (90 min) vs Van Hecke 3 (90 min) (-3). Counterfactuals: Neto 2 (Tavernier 3), Ajayi 1 (Konsa 1), Szoboszlai 2 (Rogers 2), Manzambi 11, N.Jackson 2. GW17: Kayode 6 vs Van Hecke 9 (-3). GW18: 1 vs 2 (-1). Running -7, GW19 pending |
| 17 | **Calafiori -> Hall** (free, chosen 2026-12-23; bank 1.6 -> 1.9) | Best minimum under all four on snapshot 35: +5.2 / +10.4 / +10.4 / +6.1 (lgbm / fpl_ep / rm5 / lgbm_xp); not the top single of any model. Calafiori 0 min in GW13 and GW16; Hall 90 min in each of GW11-16. Rejected (user-raised, cross-scored): Calafiori -> De Cuyper +6.5 / +5.6 / +8.8 / 0.0 (bank 1.3); Evanilson -> Thiago +3.2 / 0.0 / 0.0 / -5.4; Tavernier -> Manzambi +0.2 / +12.8 / +12.8 / -2.4; Tavernier -> Gomez (MID) +3.8 / +10.8 / +13.6 / -4.8; Tavernier -> Neto +7.8 / +10.4 / +10.4 / +3.3; Tavernier -> Alysson +0.9 / +19.2 / +19.2 / -3.9; every -4 pair (none positive under all four) | +5.2 (`lgbm`) over GW17-20 | GW17: Hall 1 vs Calafiori 0 (56 min) (+1). Counterfactuals GW17: De Cuyper 10, Thiago 2 (Evanilson 1), Manzambi 8 (Tavernier 2), Gomez (MID) 2, Neto 2. GW18: Hall 3 vs Calafiori 0 (0 min) (+3). Running +4, GW19-20 pending |
| 18 | **Konsa -> De Cuyper** (free, chosen 2026-12-28; bank 1.9 -> 0.6). Alternative not taken: roll to 2 free for GW19 | Best by mean with no model negative on snapshot 36: +4.2 / +12.4 / +16.8 / 0.0 (lgbm / fpl_ep / rm5 / lgbm_xp; bank 0.6); no single line clears +2 under all four. Rejected (user-raised 2026-12-28): Evanilson -> Thiago +1.7 / 0.0 / +1.6 / -3.9 (bank 0.4); with Konsa -> De Cuyper as a -4 pair it is unaffordable (bank -0.9) | +4.2 (`lgbm`) over GW18-21 | GW18: De Cuyper 2 (67 min) vs Konsa 1 (1 min) (+1). Counterfactuals GW18: Ødegaard 4 (Wirtz 16), Manzambi 4 (Tavernier 1), N.Jackson 2 and **Thiago 15** (Evanilson 2). Running +1, GW19-21 pending |
| 19 | **Tavernier -> Ødegaard** (free, chosen 2026-12-31; bank 0.6 -> 0.0); **bench boost** in GW19 (the last chip of the first half); Hill kept (-4 to Hume only if he is ruled out) | Best minimum under all four on snapshot 37, bench boost in GW19 counted: +8.6 / +9.4 / +10.4 / +10.8 (lgbm / fpl_ep / rm5 / lgbm_xp); also `lgbm`'s top single. Tavernier 27 min in GW18, 1-3 pts in each of GW13-18; Ødegaard 90 min in five of GW13-18. Rejected: `fpl_ep` / rm5 Tavernier -> Caicedo (+2.5 under `lgbm`), `lgbm_xp` Tavernier -> Rudoni (+0.3 under `lgbm`), Kayode -> Hume +2.8 / +11.6 / +11.8 / +14.4. Best -4 pair: + Hill -> Hume +8.5 / +13.6 / +18.5 / +22.5 net (vs the single -0.2 / +4.2 / +8.1 / +11.7; Hill `d` 75%, 44 min in GW18). Rejected (user-raised 2026-12-31): Evanilson -> Thiago +3.2 / +10.6 / +13.8 / +1.7 (1.1m short); Evanilson + Hill -> Thiago + Hume -4 +3.0 / +14.8 / +21.9 / +13.4; Evanilson -> João Pedro -0.2 / +3.8 / +5.8 / -1.1 (0.9m short; 0 min in GW13-15); Tavernier -> Rashford +2.7 / +10.6 / +13.6 / -0.4 (bank 0.0); Tavernier -> B.Fernandes +5.0 / +21.4 / +25.6 / +4.3 (4.9m short; only route sells Haaland: -0.0 under `lgbm`); + Hill -> Bogle -4 +7.6 / +6.2 / +12.1 / +6.4 (below the single under three of four) | +8.6 (`lgbm`) over GW19-22 | GW19-22 pending. Counterfactuals to track: Thiago (for Evanilson), Rashford, B.Fernandes (for Tavernier), Hume, Bogle (for Hill) |

Model plans at the GW18 decision (2026-12-28, snapshot 36, squad = GW17 picks, bank 1.9m, 1 free, bench boost left, GW18-21;
first GW18 kickoff 2026-12-29 19:30, GW19 starts 2027-01-01 20:00). Real selling prices; captain pool = 10 most owned (Haaland,
De Cuyper, Groß, Rogers, Raya, Wirtz, Calafiori, João Pedro, Gabriel, Calvert-Lewin). Hold `lgbm` 197.0 / `fpl_ep` 269.6 / rm5
256.8 / `lgbm_xp` 223.0. Best single: `lgbm` Wirtz -> Ødegaard +8.5 (-0.4 / +4.0 / -13.2 elsewhere; Wirtz 19 min in GW17); `fpl_ep`
Tavernier -> Manzambi +14.4 (`lgbm` +0.1, `lgbm_xp` -7.7); rm5 Konsa -> De Cuyper +16.8; `lgbm_xp` Rogers -> Longstaff +22.0
(`lgbm` -9.9). Best with a hit: `lgbm` Hill + Wirtz -> Gabriel + Ødegaard +10.5 net; `fpl_ep` Tavernier + Bentley -> Manzambi +
Verbruggen +22.8; rm5 Konsa + A.Becker -> De Cuyper + Verbruggen +28.8; `lgbm_xp` Rogers + Evanilson -> Longstaff + Muniz +33.1.
Cross-scored singles (lgbm / fpl_ep / rm5 / lgbm_xp): best minimum Wirtz -> O.Dango +1.7 / +7.6 / +3.2 / +8.2 (bank 3.3); **Konsa
-> De Cuyper +4.2 / +12.4 / +16.8 / 0.0 (bank 0.6; best mean with none negative)**; Konsa -> Hume +1.4 / +9.6 / +15.2 / +4.6; Bentley
-> Verbruggen +0.4 / +12.4 / +16.0 / +8.7; Tavernier -> O.Dango +0.5 / +13.2 / +8.0 / +13.7; Tavernier -> Ødegaard +7.6 / +5.2 /
+8.8 / -7.7; Evanilson -> N.Jackson +6.2 / +10.4 / +14.4 / -3.9; Evanilson -> Thiago +1.7 / 0.0 / +1.6 / -3.9 (bank 0.4; Thiago 7.9m, `ep` 3.0 vs 2.7); Tavernier -> Neto +2.6 / +5.6 / +6.4 / -4.4. Context: Konsa (ARS)
minutes 0 / 90 / 0 / 90 / 0 in GW13-17; De Cuyper 5.8m, 56% owned, 14 + 10 pts in GW16-17, FDR A3 H2 H3 A4. GW18 XI after Konsa ->
De Cuyper: `fpl_ep` / rm5 start De Cuyper, `lgbm` starts him in a 4-4-2 (bench Muharemović, Wirtz, Evanilson, Bentley),
`lgbm_xp` benches him. GW18 captain: `lgbm` + pool Rogers 4.9 (Barnes 4.9, Haaland 4.6), `fpl_ep` / rm5 Haaland 9.0, `lgbm_xp`
Calvert-Lewin 6.8. GW18 frozen 2026-12-28 (snapshot 36, `blind_gw18.json`, all four, squad = GW17 picks).

Model plans at the GW19 decision (2026-12-31, snapshot 37, squad = GW18 picks, bank 0.6m, 1 free, **bench boost in GW19** (all 15
count that week), GW19-22; first GW19 kickoff 2027-01-01 20:00). Real selling prices; captain pool = 10 most owned (Haaland, De Cuyper,
Groß, Rogers, Raya, João Pedro, Wirtz, Calafiori, Calvert-Lewin, Gabriel). Hold `lgbm` 211.7 / `fpl_ep` 282.8 / rm5 285.9 / `lgbm_xp`
176.9. Best single: `lgbm` Tavernier -> Ødegaard +8.6; `fpl_ep` / rm5 Tavernier -> Caicedo +16.6 / +18.4; `lgbm_xp` Tavernier -> Rudoni
+21.0. Best with a hit: `lgbm` Tavernier + Wirtz -> Ødegaard + Groß +9.8; `fpl_ep` Tavernier + Bentley -> Caicedo + Verbruggen +28.2;
rm5 Hill + Tavernier -> Caicedo + Elvedi +29.7; `lgbm_xp` Tavernier + Bentley -> Rudoni + Tzolakis +40.7. Cross-scored (lgbm / fpl_ep /
rm5 / lgbm_xp): **Tavernier -> Ødegaard +8.6 / +9.4 / +10.4 / +10.8 (min +8.6, bank 0.0)**; Kayode -> Hume +2.8 / +11.6 / +11.8 / +14.4;
Tavernier -> Caicedo +2.5 / +16.6 / +18.4 / +5.9; Tavernier + Bentley -> Verbruggen + Caicedo +2.1 / +28.2 / +26.6 / +13.6; Bentley ->
Leno +3.2 / +2.3 / +2.6 / +2.1. -4 pairs on top of Tavernier -> Ødegaard: + Hill -> Hume +8.5 / +13.6 / +18.5 / +22.5, + Hill ->
Vuskovic +8.3 / +13.6 / +17.7 / +9.5, + Kayode -> Hume +7.1 / +14.0 / +18.2 / +21.2 (none beats the single under `lgbm`). Bentley
(0 min in GW13-18) is a dead bench-boost slot: no keeper who starts is affordable alongside Ødegaard. GW19 captain: Haaland under all
four with the pool (`lgbm` 5.8, Ødegaard 5.9 outside the pool; `fpl_ep` Barnes 9.2 outside the pool, Haaland 7.8). GW19 frozen
2026-12-31 (snapshot 37, `blind_gw19.json`, all four, squad = GW18 picks; fresh XIs do not model the bench boost).

Model plans at the GW17 decision (2026-12-22, snapshot 35, squad = GW16 picks, bank 1.6m, 1 free, bench boost left,
GW17-20, 10 fixtures in every GW to GW22; first GW17 kickoff 2026-12-26 12:30). Real selling prices; captain pool = 10 most
owned (first plan with it). Hold `lgbm` 187.5 / `fpl_ep` 288.0 / rm5 278.4 / `lgbm_xp` 282.3. Best single: `lgbm` Tavernier ->
Neto +7.8; `fpl_ep` / rm5 Tavernier -> Alysson +19.2; `lgbm_xp` Konsa -> Ajer +14.6. Best with a hit: `lgbm` Calafiori + Wirtz ->
Gabriel + Neto +12.0; `fpl_ep` / rm5 Rogers + Tavernier -> Alysson + O.Dango +28.0 / +31.2; `lgbm_xp` Konsa + Rogers -> Ajer +
Szoboszlai +24.3. Cross-scored (lgbm / fpl_ep / rm5 / lgbm_xp): **Calafiori -> Hall +5.2 / +10.4 / +10.4 / +6.1 (bank 1.9; best
minimum)**; Konsa -> Hall same gains, bank 0.9; Tavernier -> Neto +7.8 / +10.4 / +10.4 / +3.3; Muharemović -> Hall +3.7 / +3.2 /
+3.2 / +6.1; Konsa -> De Cuyper +6.5 / +5.6 / +8.8 / +0.0; Tavernier -> Alysson +0.9 / +19.2 / +19.2 / -3.9; Tavernier ->
Szoboszlai +2.6 / +4.4 / +0.8 / +13.6; Evanilson -> N.Jackson +4.1 / +7.2 / +7.2 / -4.5. Context: Hall 5.2m, 90 min in each of
GW12-16 (10 / 3 / 2 / 9 / 7), FDR H4 H2 A4 A3; Calafiori 0 min in GW13 and GW16, sells 5.5. GW17 captain (after Calafiori ->
Hall): `lgbm` with pool Rogers 4.8 (Barnes 5.3 without the pool; Haaland 3.6), `fpl_ep` / rm5 Haaland 8.4, `lgbm_xp` Wirtz 9.9.
GW17 frozen 2026-12-22 (snapshot 35, `blind_gw17.json`, all four predictors, `captain_pool` stored; squad = GW16 picks).

Model plans at the GW16 decision (2026-12-15, snapshot 31, squad = GW15 picks, bank 1.0m, 1 free, bench boost left,
GW16-19, 10 fixtures in every GW; first GW16 kickoff 2026-12-19 12:30). Real selling prices as for GW15. Hold `lgbm` 190.8 /
`fpl_ep` 268.0 / rm5 270.5 / `lgbm_xp` 272.0. Best single: `lgbm` Tavernier -> Neto +7.3; `fpl_ep` / rm5 Konsa -> Ajayi
+15.2 / +12.8; `lgbm_xp` Rogers -> Szoboszlai +13.0. Best with a hit: `lgbm` Van Hecke + Wirtz -> Gabriel + McGinn +8.3;
`fpl_ep` / rm5 Konsa + Bentley -> Ajayi + Tzolakis +22.4 / +20.0; `lgbm_xp` Konsa + Rogers -> Kayode + Szoboszlai +19.9.
Cross-scored (lgbm / fpl_ep / rm5 / lgbm_xp): **Van Hecke -> Kayode +3.3 / +11.2 / +8.8 / +10.9 (bank 1.6; best minimum)**;
Konsa -> Kayode same gains, bank 1.0; Calafiori -> Kayode +3.0 / +11.2 / +8.8 / +10.9; Tavernier -> Neto +7.3 / +5.6 / +5.6 /
-12.3; Konsa -> Ajayi +1.4 / +15.2 / +12.8 / +0.0; Rogers -> Szoboszlai -4.0 / +3.2 / +3.2 / +13.0; Calafiori -> De Cuyper
+3.9 / +4.0 / +1.6 / +0.0; Tavernier -> Szoboszlai +2.0 / +2.4 / +2.4 / +1.0; Konsa + Tavernier -> Kayode + Neto (hit) +6.6 /
+12.8 / +10.4 / -5.4; every other hit line negative under at least one model by 4+. Van Hecke -> Gabriel 2.2m short.
Context: Van Hecke `d` 75%, FDR 4 3 4 5; Kayode FDR 3 2 2 2, `lgbm` 3.3-3.4 per GW. GW16 captain: `lgbm` Gibbs-White 5.9,
`fpl_ep` / rm5 Barnes 7.2, `lgbm_xp` Wirtz 8.1.
N.Jackson (20 in GW15; 2, 2, 2, 1 in GW11-14) checked: Evanilson -> N.Jackson +0.6 / +4.0 / +4.0 / -8.8 (bank 0.3);
Calvert-Lewin -> N.Jackson +0.5 / -4.8 / -4.8 / -12.2; with Van Hecke -> Kayode as a hit -0.1 / +11.2 / +8.8 / -1.9. FDR A4 H3 H4 A3.
Manzambi (6.3m; 11 in GW15, 45-59 min in GW14-15) checked: Rogers -> Manzambi -4.9 / +1.6 / +1.6 / -0.0 (bank 2.5);
Tavernier -> Manzambi +1.6 / +0.8 / +0.8 / -15.7; Rogers + Van Hecke -> Manzambi + Kayode (hit) -5.6 / +8.8 / +6.4 / +6.9.
Rerun 2026-12-17 (snapshot 32): Calvert-Lewin now `d` 75%. Best singles unchanged; Van Hecke -> Kayode unchanged
(+3.3 / +11.2 / +8.8 / +10.9). Calvert-Lewin -> N.Jackson +1.4 / +2.0 / -3.2 / -0.0, -> Mateta +0.1 / +6.8 / +1.6 / +0.0, -> Muniz
-1.5 / +3.6 / -1.6 / +9.2; hits Calvert-Lewin + Van Hecke -> N.Jackson + Kayode +0.7 / +9.2 / +1.6 / +6.9 (below the single under
all four). `lgbm` and `lgbm_xp` bench Calvert-Lewin in GW16 anyway (Evanilson starts).
Exhaustive 2-transfer (-4) search 2026-12-17 (snapshot 32; 85 candidate ins = top 12 per position per model, 43,754 legal
pairs; lineup evaluator matches the planner's hold totals): **no pair beats Van Hecke -> Kayode under all four.** Best worst-model
pair Van Hecke + Calafiori -> Kayode + De Cuyper +2.6 / +7.2 / +4.8 / +6.9 (below the single everywhere). Best by mean with no
model negative: Konsa + Van Hecke -> Kayode + Thiaw +1.4 / +13.6 / +11.2 / +15.8 (beats the single in 3/4, `lgbm` -1.9). Next:
Van Hecke + Bentley -> Kayode + Kelleher +0.1 / +16.0 / +13.6 / +10.3.

Model plans at the GW15 decision (2026-12-08, snapshot 26, squad = GW14 picks, bank 2.4m, 1 free, bench boost left,
GW15-18, 10 fixtures in every GW to GW22; first GW15 kickoff 2026-12-12 15:00). **Selling prices matter this week:**
`fpl transfers` prices sales at `now_cost`, so its `lgbm` lines Hill -> Gabriel (+6.3) and Calafiori + Tavernier ->
Gabriel + Dewsbury-Hall (+10.9) are 0.1-0.4m short (Hill sells 5.7, Calafiori 5.6, Tavernier 6.5). Rerun with
`sell_prices` (buy price from `entry_transfers`, else first `element_history` value): hold `lgbm` 193.6 / `fpl_ep` 270.0 /
rm5 277.6 / `lgbm_xp` 250.8. Best single: `lgbm` Tavernier -> Dewsbury-Hall +5.4; `fpl_ep` Gomez -> Barnes +20.8; rm5
Rogers -> Barnes +12.0; `lgbm_xp` Gomez -> Lewis-Potter +21.1. Best with a hit: `lgbm` Wirtz + Calafiori -> Gabriel +
Dewsbury-Hall +10.6; `fpl_ep` Evanilson + Gomez -> McBurnie + Barnes +31.2; rm5 Bentley + Rogers -> Roefs + Barnes +18.4;
`lgbm_xp` Evanilson + Gomez -> Lewis-Potter + McBurnie +35.7. Cross-scored (lgbm / fpl_ep / rm5 / lgbm_xp):
**Gomez -> Barnes +3.7 / +20.8 / +12.0 / +8.3 (bank 1.0; best minimum)**; Tavernier -> Barnes +4.0 / +12.0 / +8.8 / +1.3;
Rogers -> Barnes +1.2 / +20.8 / +12.0 / +8.3; Gomez -> Dewsbury-Hall +5.2 / +7.2 / +6.4 / +0.4; Tavernier -> Dewsbury-Hall
+5.4 / -1.6 / +3.2 / -6.6; Gomez -> Lewis-Potter -0.9 / +11.2 / +3.2 / +21.1; Evanilson -> McBurnie -3.8 / +14.4 / +5.6 /
+18.5; Gomez + Tavernier -> Barnes + Dewsbury-Hall (hit) +5.1 / +15.2 / +11.2 / -2.4; Calafiori -> Gabriel unaffordable
(-0.2). Context: Barnes NEW 6.4m, 2 / 7 / 9 / 15 / 2 pts GW10-14, FDR a2 a4 h4 h3 (harder than Gomez's h3 h2 a3 a3; the
horizon ignores difficulty); Gomez 5.1m, 9 / 3 / 2 / 3 / 3, benched GW14. Recommended Gomez -> Barnes, no hit. GW15
lineup after it: Barnes starts for all four; captain Haaland (6.0) for `lgbm`, Wirtz for the others; `lgbm` benches
Tavernier, the others bench Rogers (bench also Konsa, Bentley, Calafiori).
Cunha checked 2026-12-09 (snapshot 27; user's idea): MUN MID 7.7m, 1 / 2 / 5 / 1 / 1 / 1 / 14 pts GW8-14, minutes 45 / 65 /
90 / 45 / 27 / 29 / 68, FDR a2 a5 h3 h2; GW15-18 predicted 14.8 / 16.8 / 17.6 / 9.1 vs Barnes 17.9 / 32.8 / 28.0 / 20.3.
Gomez -> Cunha unaffordable (-0.3m). Gains: Rogers -> Cunha -1.7 / +4.8 / +1.6 / -2.2; Tavernier -> Cunha +1.1 / -4.0 /
-1.6 / -9.3; Gibbs-White -> Cunha -8.3 / -9.2 / -7.2 / -5.8; Gomez + Rogers -> Barnes + Cunha (hit) -1.9 / +16.8 / +8.0 /
+4.3 (below Gomez -> Barnes alone under every model). Not recommended: one haul on low minutes.
Groß checked 2026-12-11 (snapshot 28; user's idea): BHA MID 6.4m, 47.8% owned, 90 min in every GW8-14, 0 / 2 / 10 / 4 /
2 / 3 / 3 pts, FDR h3 h2 a3 a3; GW15-18 predicted 16.3 / 12.0 / 17.6 / 11.3. Gains: Gomez -> Groß +2.1 / 0.0 / +1.6 / 0.0
(bank 1.0; he would mostly sit on the bench); Rogers -> Groß -0.4 / 0.0 / +1.6 / -0.7; Tavernier -> Groß +2.4 / -8.8 /
-1.6 / -7.7; Gomez + Rogers -> Barnes + Groß (hit) -0.6 / +16.8 / +8.0 / +4.3. Gomez -> Barnes (unchanged on snapshot 28,
+3.7 / +20.8 / +12.0 / +8.3) still beats every Groß route under every model.
De Cuyper / Vuskovic checked 2026-12-11 (snapshot 28; user's idea; both BHA DEF, FDR h3 h2 a3 a3). De Cuyper 5.7m, 52.6%
owned, 1 / 9 / 6 / 1 / 2 / 5 / 6 pts GW8-14 (67-90 min), GW15-18 13.2 / 14.0 / 16.0 / 9.9. Vuskovic 5.4m, 1 / 6 / 12 / 0 / 1
/ 5 / 9 (90 min except 43 in GW12), 10.6 / 15.2 / 21.6 / 7.8. Best routes: Calafiori or Konsa -> De Cuyper +2.6 / +2.0 /
+0.8 / +1.6 (positive under all four, small); Calafiori or Konsa -> Vuskovic +0.4 / +3.2 / +6.4 / 0.0; Muharemović /
Van Hecke / Hill -> either is negative under at least one model (Hill -> -12 to -23 under the `ep` models). With Barnes as a
hit: Gomez + Calafiori -> Barnes + De Cuyper +2.4 / +16.8 / +8.8 / +5.9, below Gomez -> Barnes alone under every model.
Calafiori -> De Cuyper is a candidate for the GW16 free transfer.

GW15 frozen 2026-12-11 (snapshot 29, `blind_gw15.json`, all four predictors, squad = GW14 picks, no `entry`). No flags in
the new squad. GW15 lineup on the frozen predictions after Gomez -> Barnes: XI A.Becker; Hill, Muharemović, Van Hecke;
Wirtz, Barnes, Gibbs-White + Tavernier (three models) or Rogers (`lgbm`); Evanilson, Calvert-Lewin, Haaland; bench
Konsa, Bentley, Calafiori + Rogers / Tavernier. Captain Wirtz (rm5 9.2, `lgbm_xp` 9.1), Barnes (`fpl_ep` 8.2, tied
with Wirtz), Haaland (`lgbm` 6.0, Gibbs-White 5.6). The GW14 Barnes counterfactual becomes moot from GW15 (owned).
Captain advice 2026-12-11: Wirtz (C), Haaland (V). Frozen GW15 (rm5 / fpl_ep / lgbm / lgbm_xp): Wirtz 9.2 / 8.2 / 3.8 / 9.1
(mean 7.6, h3, 34% owned), Haaland 5.4 / 6.2 / 6.0 / 4.0 (mean 5.4, h4, 77% owned), Barnes 7.0 / 8.2 / 4.6 / 5.1. `lgbm`
is the outlier on Wirtz (3.8). Captain record so far: GW12 Haaland 9 vs Wirtz 7, GW13 Wirtz 10 vs Haaland 8, GW14 Haaland 6
vs Wirtz 2.

Model plans at the GW14 decision (2026-12-04, snapshot 24, squad = GW13 picks, bank 0.8m, 1 free, bench boost left,
GW14-17). Hold = `lgbm` 186.6 / `fpl_ep` 286.4 / `rolling_mean_5` 276.0 / `lgbm_xp` 224.5. Best single per model: `lgbm`
Wirtz -> Gibbs-White +9.4 (but -30.0 / -20.8 / -25.8 elsewhere: Wirtz `ep_next` 11.0); `fpl_ep` Palmer -> Barnes +21.6;
`rolling_mean_5` Calvert-Lewin -> McBurnie +13.4 (McBurnie suspended for GW14, status `s`); `lgbm_xp` Tavernier -> Alysson
+36.7 (`lgbm_xp` gives Alysson a flat 10.3). Best with one hit: `lgbm` Calafiori + Tavernier -> Murillo + Gibbs-White
+11.3 net; `fpl_ep` Rogers + Palmer -> O.Dango + Barnes +28.8; rm5 Palmer + Calvert-Lewin -> Barnes + McBurnie +21.4;
`lgbm_xp` Tavernier + Calvert-Lewin -> Alysson + Barry +59.1. Cross-scored (lgbm / fpl_ep / rm5 / lgbm_xp):
Palmer -> Gibbs-White +7.0 / +16.8 / +8.0 / +7.0 (bank 2.5); Rogers -> Gibbs-White +5.0 / +16.8 / +8.0 / +7.6;
Tavernier -> Barnes +2.0 / +10.8 / +8.0 / +6.1; Palmer -> Barnes -2.1 / +21.6 / +12.0 / +5.5; Calafiori -> Murillo
+4.2 / 0 / 0 / +2.6; Palmer + Tavernier -> Barnes + Gibbs-White (hit) +5.0 / +23.6 / +12.0 / +9.1 (below the single move
under `lgbm`); Tavernier -> Gibbs-White unaffordable (-0.2m). Gibbs-White NFO 7.9m, fixtures BHA(h4) SUN(a3) EVE(h3)
MUN(a3), `lgbm` 5.6 per GW, 8 pts GW13 (12.5% owned). Palmer CHE 9.6m, `ep_next` 2.0, 2 pts in each of GW10-13.
GW14 lineup after Palmer -> Gibbs-White: captain Wirtz for `fpl_ep` / rm5 / `lgbm_xp`, Gibbs-White (5.6) for `lgbm`;
`lgbm` and rm5 XI A.Becker; Hill, Muharemović, Van Hecke; Tavernier, Rogers, Wirtz, Gibbs-White; Evanilson,
Calvert-Lewin, Haaland (bench Bentley, Konsa, Calafiori, Gomez). First GW14 kickoff 2026-12-05 12:30.
GW14 frozen 2026-12-04 (snapshot 24, `blind_gw14.json`, all four predictors, squad = GW13 picks, no `entry`).
Barnes considered 2026-12-04 (user's idea): NEW 6.2m, 2 / 2 / 7 / 9 / 15 pts GW9-13 (all 90'), SUN(h2) IPS(a2) BRE(a4)
MCI(h4). Palmer -> Gibbs-White minus Palmer -> Barnes: `lgbm` +9.1, `fpl_ep` -4.8, rm5 -4.0, `lgbm_xp` +1.5 (models
split). Palmer -> Barnes leaves 4.2m in the bank; GW14 captain Wirtz for three models, Rogers for `lgbm`.
User chose Gibbs-White over Barnes (trusting `lgbm`). Counterfactual to track: Barnes vs Gibbs-White GW14-17.

Model plans at the GW13 decision (2026-11-30, snapshot 21, squad = GW12 picks, bank 2.5m, 1 free, bench boost
left, GW13-16; no blank / double GWs; squad all fit). Hold = `lgbm` 200.1 / `fpl_ep` 287.6 / `rolling_mean_5` 292.0 /
`lgbm_xp` 192.2. Best single per model: `lgbm` Calafiori -> Gabriel +6.0; `fpl_ep` Haaland -> McBurnie +18.8;
`rolling_mean_5` Calvert-Lewin -> McBurnie +24.0; `lgbm_xp` Davis -> Branthwaite +16.7. Best 2 (one hit) per model:
`lgbm` Calafiori + Gomez -> De Cuyper + Gibbs-White +7.0 net; `fpl_ep` Palmer + Haaland -> McBurnie + Okafor +32.8;
`rolling_mean_5` Davis + Calvert-Lewin -> Hill + McBurnie +36.0; `lgbm_xp` Davis + Haaland -> Branthwaite + Barry +25.4.
Cross-scored (lgbm / fpl_ep / rm5 / lgbm_xp): Davis -> Hill +4.5 / +16.4 / +16.0 / +5.2 (best minimum);
Calafiori -> Hill +4.0 / +16.4 / +16.0 / +5.2; Calafiori -> Gabriel +6.0 / +3.2 / +11.2 / +1.1 (bank 0.3 at `now_cost`,
selling price may block it); Palmer -> Gibbs-White +2.7 / +14.0 / +4.0 / +9.7 (frees 1.9m); Haaland -> McBurnie
-6.3 / +18.8 / +23.2 / +8.3; Calvert-Lewin -> McBurnie +0.5 / +12.0 / +24.0 / +3.5. With a hit: Davis -> Hill + Palmer ->
Gibbs-White +3.2 / +22.0 / +16.0 / +10.5 (worse than the single move under `lgbm`). Context: Palmer 2, 2, 2 pts in
GW10-12, `ep_next` 2.0, benched by three models; McBurnie 12 / 13 / 12 in his last three (2.9% owned).
GW13 lineup after Davis -> Hill: captain Wirtz (`lgbm` 5.7, `fpl_ep` 9.0, `rolling_mean_5` 8.4; `lgbm_xp` Konsa).
`lgbm` XI A.Becker; Konsa, Hill, Van Hecke; Tavernier, Rogers, Palmer, Wirtz; Evanilson, Calvert-Lewin, Haaland
(bench Bentley, Muharemović, Calafiori, Gomez); the other three start Muharemović and bench Palmer.
Palmer -> Szoboszlai checked 2026-11-30 (snapshot 21): 6.8m LIV MID (3rd Liverpool with A.Becker + Wirtz), 0 / 1 / 7 /
9 / 10 pts GW8-12, `ep_next` 6.8, FDR 2h 4a 3h 3h; frees 2.9m (bank 5.4). Gains -3.7 / +14.4 / +6.4 / +0.0; with Davis
-> Hill (hit) -3.2 / +22.4 / +18.4 / +1.2. Weaker than Palmer -> Gibbs-White under `lgbm` and `lgbm_xp`.
GW13 frozen 2026-11-30 (snapshot 21, `blind_gw13.json`, all four predictors, squad = GW12 picks, no `entry`).
2026-12-03: `manual` added to `blind_gw13.json` from `entry_picks` (A.Becker; Van Hecke, Calafiori, Hill; Palmer,
Tavernier, Rogers, Wirtz (V); Calvert-Lewin, Haaland (C), Evanilson; bench Bentley, Konsa, Muharemović, Gomez).
`blind-score` refused GW13 until FPL set `finished` on every fixture: the flag lags the final whistle by about a
day (snapshot 23 on 2026-12-03 had 9 played fixtures still `false`). Scored 2026-12-04 on snapshot 24.

Model plans at the GW12 decision (2026-11-25, snapshot 17, squad = GW11 picks, bank 1.6m, 2 free, GW12-15;
hold = `lgbm` 200.6 / `fpl_ep` 262.0 / `rolling_mean_5` 291.6 / `lgbm_xp` 175.0). Best per model: `lgbm` Raya +
Calafiori -> A.Becker + Gabriel (+10.5; bank 0.2 at `now_cost`, about -0.2 after selling prices: Raya bought 6.0,
sells 6.1); `fpl_ep` Mbeumo + Bentley -> Wirtz + Roefs (+48.4; `lgbm` +4.9); `rolling_mean_5` Palmer + Davis ->
Wirtz + Hill (+34.4); `lgbm_xp` Haaland + Mbeumo -> Barry + Wirtz (+43.5). Cross-scored gains (lgbm / fpl_ep /
rm5 / lgbm_xp): `lgbm` plan +10.5 / +12.0 / +13.2 / +7.6; Raya + Mbeumo -> A.Becker + Wirtz +6.4 / +37.6 / +14.0 /
+33.6 (bank ~2.6); Mbeumo -> Wirtz alone +2.6 / +28.4 / +16.8 / +27.0; 3 with a hit (+Calafiori -> Gabriel)
+9.0 / +36.4 / +26.0 / +29.6. Context: Raya shoulder 50%, Bentley 0 minutes all season, Davis calf 75%;
Calvert-Lewin -> N.Jackson no longer in any plan. GW12 captain: `lgbm` Haaland 5.0 (at ARS, FDR 5), the
`ep` models Wirtz.

Palmer -> B.Fernandes checked 2026-11-26 (snapshot 18; Raya now 6.2, still 50%): Bruno 11.6m vs Palmer 9.8m,
GW12-15 `lgbm` 20.6 vs 20.2. Alone it is ~0.2m short and +0.9 / +2.8 / +0.0 / +8.9 (lgbm / fpl_ep / rm5 /
lgbm_xp). With Raya -> A.Becker +5.2 / +12.0 / -2.8 / +15.5; with Mbeumo -> Wirtz +3.5 / +30.0 / +16.8 / +35.9;
the Raya + Mbeumo -> A.Becker + Wirtz recommendation is +6.9 / +37.6 / +14.0 / +33.6 on the same snapshot. Palmer's
fixtures turn hard in GW14-15 (LIV h, MCI a) vs Bruno COV h, CRY a: revisit then, not now.

GW12 frozen 2026-11-27 (snapshot 20, `blind_gw12.json`, all four predictors; squad in the file = GW11 picks, so no
`entry` rows). Lineup for the new squad from the frozen predictions: `lgbm` captain Haaland 5.0 (Wirtz 4.9), bench
Bentley, Gomez, Muharemović, Davis; `fpl_ep` / `lgbm_xp` captain Wirtz; `rolling_mean_5` Konsa. Davis back to 100%.

Mbeumo -> Groß checked 2026-11-27 (snapshot 19): Groß 6.3m, GW12-15 `lgbm` 19.1 vs Wirtz 19.5 / Mbeumo 16.4.
Gains (lgbm / fpl_ep / rm5 / lgbm_xp): Mbeumo -> Groß +2.7 / +5.2 / +1.6 / +3.1 vs -> Wirtz +3.2 / +28.4 / +16.8 / +26.7;
Raya + Mbeumo -> A.Becker + Groß +7.0 / +14.4 / -1.2 / +9.7 (bank 3.7) vs + Wirtz +7.5 / +37.6 / +14.0 / +33.3 (bank 2.5).
Mbeumo + Palmer -> Groß + B.Fernandes (affordable, bank 1.3) only +1.8 / +5.2 / +1.6 / +4.2. Wirtz beats Groß under
every model; Groß's only edge is 1.2m more bank.

Rerun 2026-11-20 (snapshot 16, same squad / bank): `lgbm` and `rolling_mean_5` unchanged (207.1 -> 212.9;
305.6 -> 324.0, 2-transfer best Calafiori + Calvert-Lewin -> Vuskovic + N.Jackson +4 net). `fpl_ep` 306.8 ->
340.0 (+33.2), best 2 = Calvert-Lewin + Haaland -> N.Jackson + Barry (+16 net over 1). `lgbm_xp` 216.1 -> 248.5,
best 2 = Calafiori + Haaland -> Gabriel + N.Jackson (+17.4 net). GW11 captains: `lgbm` Palmer 5.52, `fpl_ep` /
`lgbm_xp` N.Jackson (11.0 / 9.6), `rolling_mean_5` Konsa 9.0. Frozen as `blind_gw11.json`.

Model plans at the GW11 decision (snapshot 15, squad = GW10 picks, bank 1.6m, 1 free, GW11-14): 0 transfers
`lgbm` 207.1 / `fpl_ep` 323.2 / `rolling_mean_5` 305.6 / `lgbm_xp` 289.5. 2 transfers (one hit): `lgbm`
Calafiori + Calvert-Lewin -> Tarkowski + N.Jackson +6.1 (net +0.3 over the single transfer); `fpl_ep`
Palmer + Calvert-Lewin -> Ayari + N.Jackson (+10 net); `rolling_mean_5` Calafiori + Calvert-Lewin ->
Vuskovic + N.Jackson (+4 net); `lgbm_xp` Rogers + Palmer -> Neto + Iwobi. Captain GW11: `lgbm` Palmer
5.5 (Haaland 5.3), `fpl_ep` / `rolling_mean_5` Konsa, `lgbm_xp` Evanilson.

Model plans at the GW10 decision (2026-11-03/05): `lgbm` Gibbs-White -> Mbeumo +5.0; `fpl_ep`
Calvert-Lewin -> N.Jackson +12.0 (totals ~80 above `lgbm`, compare differences only); `lgbm_xp` Davis ->
De Cuyper (+49.5 for 3 transfers: not credible).

GW10 outcomes for the other candidates (actual vs [rolling_mean_5 / fpl_ep / lgbm_xp] predicted):
- N.Jackson 11 [7.8 / 8.2 / 7.5]; Calvert-Lewin 2 [3.4 / 2.8 / 2.8]: `fpl_ep`'s transfer would have gained 9.
- Vuskovic 12 [6.8 / 6.5 / 5.1]; De Cuyper 6 [7.4 / 7.8 / 9.6]; Davis -1 [1.2 / 1.0 / 1.2].
- Mbeumo 2 [4.2 / 4.8 / 6.8]; Gibbs-White 5 [1.6 / 1.5 / 2.1] (he was predicted very low).
- Groß 10 [5.4 / 3.2 / 3.4].
One GW per line: do not conclude from a single row. The ledger exists so the sums over many GWs are honest.

## 5. Reading the evidence so far (2026-12-31, after GW18)
- GW18 update: `lgbm` best fresh (0.448) and best per-player for the third GW running (MAE 2.10, Spearman 0.353); over GW11-18 it
  leads fresh (0.363 vs 0.30-0.32), the user's squad (0.806) and MAE in all eight live GWs. Its captain record on the user's squad
  GW11-18 is now the best (49 vs user 42, `fpl_ep` 33; hindsight 98), after GW18's Barnes 15 / Rogers 16 calls. Ledger: Gomez ->
  Barnes finished +6; Thiago (rejected in GW17 and GW18) scored 15.
- GW17 update: the user's lineup hit the hindsight ceiling (51 / 51) by captaining Haaland against `lgbm`'s pool pick; no model's
  own captain scored more than 2 on the user's squad. `lgbm` keeps the per-player lead (best MAE 7 / 7 live GWs, mean Spearman
  0.317 vs 0.23-0.28). Ledger: Palmer -> Gibbs-White finished -9 (the second `lgbm`-favoured MID swap to lose, after Mbeumo -16).
  The four "best minimum" transfers since GW14 now stand -9 / -6 / -6 / +1.
- GW16 update: the user's bad week (62, rank 1.77m -> 2.41m) came from two `lgbm` lineup calls, not from transfers: captain
  Gibbs-White (2) over Barnes (18) and Calvert-Lewin (11) benched; together 25 of the 26-pt gap to hindsight. The ep / form
  models' lineup would have scored 75. Yet `lgbm` had its best per-player week (Spearman 0.429). Its captain record over GW11-16
  (32) is no better than `fpl_ep` (29) or the user (28); hindsight 70. Transfers: Davis -> Hill finished +18; the three since are
  -5 / -6 / -3 running, each a "best minimum across models" pick with a predicted gain of +3-7, i.e. inside noise.
- GW15 update: `lgbm` best fresh (0.318, all four low) and best on the user's squad (0.862, the only model to captain
  Haaland and start Rogers). Over GW11-15 `lgbm` leads fresh (0.369 vs `fpl_ep` 0.323, `lgbm_xp` 0.315, rm5 0.280),
  `entry` (0.836 vs 0.763-0.770) and MAE (2.07 vs 2.17-2.36); Spearman is a near tie (0.296 vs rm5 0.286). n=5: the
  per-player MAE edge is consistent (best or tied in all five GWs), squad scores still noisy. Ledger: the GW12 pair
  finished +14 (above `lgbm`'s +7.5, far below the `ep` models' +37.6); Palmer and Gomez both outscored their
  replacements in GW15 (-5, -8).
- GW14 update: `lgbm_xp` best fresh (0.433) and best per-player Spearman (0.291); `lgbm` second fresh (0.363), MAE tied
  with `lgbm_xp`. Over GW11-14 `lgbm` still leads fresh (0.382 vs `lgbm_xp` 0.331, `fpl_ep` 0.329, rm5 0.276), and has
  the best MAE in 3 of 4 GWs (tied in the 4th). The user's own lineup beat every model on the same 15 (0.825 vs
  0.754-0.789). Calvert-Lewin -> N.Jackson (the `ep` / form models' GW11 pick) would have cost 24 pts over GW11-14.
- GW13 update: `lgbm` best fresh (0.576, the best single-GW score by any model) and best per-player for the third
  GW running; over GW11-13 `lgbm` now leads fresh (0.388 vs `fpl_ep` 0.358). `lgbm_xp` last on fresh and on the
  user's squad. n=3 for `lgbm`: still noise-level, but the per-player edge is consistent.
- GW12 update: `lgbm` best per-player for the second GW running (MAE 2.06, Spearman 0.348) and best on the
  user's squad (0.790); `fpl_ep` best fresh squad again (0.370). Over GW11-12 `fpl_ep` 0.364 > `lgbm_xp`
  0.325 > `lgbm` 0.294 > `rolling_mean_5` 0.245 (fresh).
- `fpl_ep` leads on fresh squads over 5 GWs (0.471), but its per-player ranking is no better than the
  others (Spearman 0.21-0.38 for every model), and it is flat across the horizon (ignores fixtures).
- `lgbm_xp(ep)` is second on fresh squads (0.410, n=3) and best on the user's squad (GW9 0.886, GW11 0.852).
- `lgbm` (what `fpl transfers` uses): first live GW11 = worst-but-one fresh (0.260) and best per-player
  (MAE 2.12, Spearman 0.328). One GW; no conclusion yet.
- Lineup choice from the user's squad: models captured 0.69-0.85 in GW11, the user 0.815.
- Backtest numbers (leak-free `lgbm` 0.38-0.42, `xp` leaks) are in [decisions.md](decisions.md); live
  scores here are the only clean test. A difference needs several GWs (10+) before it is more than noise.

## 6. Recording (every GW, same PR as the wiki update)
1. Before kickoff: `fpl snapshot`, then `fpl blind-pick --gw N --model` (adds `lgbm` and `lgbm_xp(ep)`);
   check all four predictors printed. If the user made a transfer not yet stored, add it to the file under
   `manual` (xi / captain / bench) as for GW10. After the deadline, rebuild `manual` from `entry_picks`
   (the GW11 hand entry had two wrong ids: the 4.0m GK Palmer (301) and DEF Gomez (359), and a stale XI;
   `blind-score` then fails with an infeasible lineup).
2. After the GW: `fpl snapshot`, `fpl history`, `fpl blind-score --gw N`, `--all`. Add rows to sections 1-2
   and update the means. Add the user's real points (from `entry_gameweeks`) and the `manual` XI score.
3. Section 3 is printed by `blind-score` (`per-player` lines); copy n / MAE / Spearman. The `manual` line
   gives the user's own team (needs the `manual` key in the frozen file).
4. Section 4: when a transfer is chosen, add a row with every model's plan line; when its horizon ends,
   fill "Realised". Also note transfers each model proposed but the user did not make (counterfactual).
5. Never put the entry id or `data/` files in this page.
