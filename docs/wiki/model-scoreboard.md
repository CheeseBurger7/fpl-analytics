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
| **Mean** | | 0.346 (n=7) | 0.421 (n=7) | 0.382 (n=4) | 0.363 (n=6) |

Same GWs only (GW9-14): rolling_mean_5 0.349, fpl_ep 0.390, lgbm_xp(ep) 0.363. GW11-14 (all four):
rolling_mean_5 0.276, fpl_ep 0.329, lgbm 0.382, lgbm_xp(ep) 0.331.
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
file): GW10 48 / 71 = 0.676, GW11 44 / 54 = 0.815, GW12 62 / 81 = 0.765, GW13 45 / 50 = 0.900, GW14 47 / 57 = 0.825 (mean 0.796, n=5) (best XI + captain from the same 15, no auto-subs).
GW14 gap (10): captain Haaland 6 vs Calvert-Lewin 13 (+7); Konsa 3 / Gomez 3 benched for Hill 1 / Calafiori 2.
GW11 hindsight: Calvert-Lewin (9) as captain instead of Haaland (2) was the main gap (+7). Use it to see how much
lineup / captain choice cost, independent of which model was followed.

User's real points: GW8 63, GW9 77, GW10 48 (18 on the bench: Muharemović 10, Gomez 9, Davis -1), GW11 44
(6 on the bench; overall rank 1.93m -> 1.61m), GW12 62 (captain Wirtz 7 x2; 19 on the bench: Davis 9,
Muharemović 8, Gomez 2; overall rank 1.61m -> 1.23m), GW13 46 (captain Haaland 8 x2, Wirtz 10 was vice; 3 on the
bench; overall rank 1.23m -> 1.30m), GW14 47 (captain Haaland 6 x2; 8 on the bench: Konsa 3, Gomez 3, Van Hecke 2;
overall rank 1.30m -> 1.35m).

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

MAE and Spearman are within noise of each other on every GW so far; `lgbm_xp(ep)` had the best MAE in
GW9 and the worst Spearman in GW10. GW11 (first live `lgbm`): `lgbm` best on both MAE and Spearman, yet
its fresh squad was the second worst (40): per-player accuracy and squad captured fraction disagree.
GW12: `lgbm` best on both again (MAE 2.06, Spearman 0.348), fresh squad second (54).
GW13: `lgbm` best on both for the third GW running (MAE 1.86, Spearman 0.227; every model's Spearman low) and
best fresh squad (76).
GW14: `lgbm`'s streak ends: `lgbm_xp` best Spearman (0.291) and MAE tied with `lgbm` (2.09 vs 2.10); `lgbm_xp` also
best fresh (68). `lgbm` has beaten `fpl_ep` on MAE in all four live GWs (by 0.22-0.42).

## 4. Transfer ledger: which model proposed what, and what happened
Record each real transfer and the plan lines of every model at decision time, then fill "realised" once
the horizon is over (compare the transfer's player points with the sold player's, not with the model total).

| GW | Real transfer | Proposed by | Predicted gain (horizon) | Realised |
|---|---|---|---|---|
| 10 | Gibbs-White -> Mbeumo | `lgbm` (+5.0 over GW10-12; `fpl_ep` did not propose it) | +5.0 over GW10-12 (Mbeumo 15.4 vs Gibbs-White 9.6) | GW10: Mbeumo 2, Gibbs-White 5 (-3). GW11: Mbeumo 1 (21 min), Gibbs-White 2 (-1). GW12: Mbeumo 1 (45 min; already sold), Gibbs-White 13. **Final GW10-12: 4 vs 20 = -16** |
| 11 | **None** (user kept Calvert-Lewin, rolled the free transfer; counterfactual: Calvert-Lewin -> N.Jackson) | `lgbm` +5.9, `fpl_ep` +20.0, `rolling_mean_5` +18.4 (all best 1-transfer); `lgbm_xp` proposed Rogers -> Neto instead | +5.9 (`lgbm`) over GW11-14 if made | GW11: Calvert-Lewin 9, N.Jackson 2: holding gained +7. GW12: 7 vs 2 (+5). GW13: 2 vs 2 (0). GW14: 13 vs 1 (+12). **Final GW11-14: 31 vs 7 = +24 for holding** (`fpl_ep` / rm5 predicted +20.0 / +18.4 the other way) |
| 12 | **Raya -> A.Becker, Mbeumo -> Wirtz** (both free, made 2026-11-27; bank ~2.5m) | Hybrid of `lgbm` (keeper: Raya shoulder 50%) and the `ep` models (Wirtz); cross-scored on snapshot 19: `lgbm` +7.5, `fpl_ep` +37.6, `rolling_mean_5` +14.0, `lgbm_xp` +33.3. Rejected: `lgbm`'s Raya + Calafiori -> A.Becker + Gabriel (+10.5, ~0.2m short), Palmer -> B.Fernandes, Mbeumo -> Groß | +7.5 (`lgbm`) over GW12-15 | GW12: A.Becker 3 vs Raya 2 (+1); Wirtz 7 (captained, 14) vs Mbeumo 1 (45 min) (+6 before captaincy). GW13: A.Becker 2 vs Raya 2 (0); Wirtz 10 vs Mbeumo 4 (+6). GW14: A.Becker 3 vs Raya 3 (0); Wirtz 2 vs Mbeumo 2 (0). Running +13 (before captaincy), GW15 pending |
| 13 | **Davis -> Hill** (free, made 2026-11-30; bank 2.5 -> 0.8) | Positive under all four on snapshot 21: +4.5 / +16.4 / +16.0 / +5.2 (lgbm / fpl_ep / rm5 / lgbm_xp); not the top line of any single model | +4.5 (`lgbm`) over GW13-16 | GW13: Hill 8 vs Davis 1 (+7). GW14: 1 vs 1 (0). Running +7, GW15-16 pending |
| 14 | **Palmer -> Gibbs-White** (free, made 2026-12-04; bank 0.8 -> 2.4) | Positive under all four on snapshot 24: +7.0 / +16.8 / +8.0 / +7.0 (lgbm / fpl_ep / rm5 / lgbm_xp); best minimum | +7.0 (`lgbm`) over GW14-17 | GW14: Gibbs-White 3 vs Palmer 5 (82 min) (-2). Counterfactual Barnes 2 (Gibbs-White +1). Running -2, GW15-17 pending |
| 15 | **Gomez -> Barnes** (free, made 2026-12-11; bank 2.4 -> 1.0) | `fpl_ep`'s best single; positive under all four with real selling prices on snapshot 26: +3.7 / +20.8 / +12.0 / +8.3 (lgbm / fpl_ep / rm5 / lgbm_xp); best minimum. Rejected: Cunha, Groß, De Cuyper, Vuskovic routes (all below it under every model) | +3.7 (`lgbm`) over GW15-18 | pending |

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

## 5. Reading the evidence so far (2026-12-07, after GW14)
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
