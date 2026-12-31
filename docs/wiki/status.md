# Status (last updated: 2026-12-31, GW18 scored, GW19 plan (bench boost) + frozen, Tavernier -> Ødegaard chosen; earlier: 2026-12-28, GW17 scored, GW18 plan + frozen, Konsa -> De Cuyper chosen; earlier: 2026-12-22, GW16 scored, captain pool, GW17 plan + frozen, Calafiori -> Hall chosen 2026-12-23; earlier: 2026-12-15, GW15 scored, GW16 plan; earlier: 2026-12-11, GW15 transfer + frozen; earlier: 2026-12-08, GW15 plan; earlier: 2026-12-07, GW14 scored; earlier: 2026-12-04, GW13 scored, GW14 plan + frozen; earlier: 2026-11-30, GW12 scored, GW13 plan + frozen; earlier: 2026-11-27, GW12 transfers + frozen; earlier: 2026-11-25, GW11 scored; earlier: 2026-11-20, GW11 rerun + frozen; earlier: 2026-11-09 GW10 scored; earlier: 2026-11-05 GW10 frozen, Mbeumo transfer chosen; earlier: 2026-11-03 GW9 scored; earlier: 2026-10-29 open-questions pass, `xp` DGW fix, odds ingest)

## Done
| PR | What |
|---|---|
| #1 | License, CI, contributing notes, disclaimer |
| #2 | Historical import from the vaastav dataset (2016-17..2025-26) |
| #3 | Leakage-free per-fixture feature builder (`fpl.features`) |
| #4 | Walk-forward backtest harness + baseline predictors (`fpl.backtest`) |
| #5 | MILP squad/lineup optimizer + captured-fraction metric (`fpl.optimizer`) |
| #8 | Live adapter `fpl.live` + `fpl blind-pick`; GW8 2026-27 picks frozen |
| #10 | `fpl blind-score` scorer |
| #10 | `fpl blind-score` scorer; GW8 scored (fresh fpl_ep 0.607, rolling_mean_5 0.324) |
| (this PR) | `blind-score` prints per-player MAE / Spearman and scores the hand-added `manual` team as predictor `manual` (GW10: 48 / 71 = 0.676); tests added; GW11 predictions run 2026-11-09 (see model-scoreboard.md ledger) |
| (this PR) | New [model-scoreboard.md](model-scoreboard.md): per-model live scores and transfer ledger; `blind-pick --model` now also freezes plain `lgbm` (was missing: GW8-10 have no live `lgbm` score); GW10 scored 2026-11-09 (fresh rolling_mean_5 0.547, fpl_ep 0.466, lgbm_xp(ep) 0.399; user's real team 48 pts, 18 on bench); 3-GW means in the standing chores |
| (this PR) | GW12 scored (fresh rm5 0.315, fpl_ep 0.370, lgbm 0.327, lgbm_xp 0.273; user 62 = 0.765; `lgbm` best per-player); GW13 plan (Davis -> Hill, positive under all four) and freeze (snapshot 21) |
| (this PR) | GW13 scored (snapshot 24, ceiling 132): fresh rm5 0.364, fpl_ep 0.348, **lgbm 0.576**, lgbm_xp 0.242; user 46 (XI 45 / 50 = 0.900); `lgbm` best per-player (MAE 1.86) for the third GW; Davis -> Hill +7 in GW13; GW14 plan (Palmer -> Gibbs-White, positive under all four) and freeze (snapshot 24) |
| (this PR) | GW14 scored (snapshot 25, ceiling 157): fresh rm5 0.248, fpl_ep 0.242, lgbm 0.363, **lgbm_xp 0.433**; user 47 (XI 47 / 57 = 0.825, beat all four models on the same 15); `lgbm_xp` best Spearman (0.291), MAE tied with `lgbm`; Calvert-Lewin hold final +24 over GW11-14; Palmer -> Gibbs-White -2 in GW14; GW15 plan (Gomez -> Barnes, positive under all four; selling prices block `lgbm`'s Gabriel lines); user made Gomez -> Barnes; GW15 frozen (snapshot 29) |
| (this PR) | GW15 scored, GW16 plan (Van Hecke -> Kayode; exhaustive -4 pair search: none beats it under all four) and freeze (snapshot 33). GW15 (snapshot 30, ceiling 157): fresh rm5 0.299, fpl_ep 0.299, **lgbm 0.318**, lgbm_xp 0.248; user 50 (XI 50 / 65 = 0.769); `lgbm` on the user's 15 0.862 (others 0.692); `lgbm` best MAE (2.20); GW12 transfers final +14 over GW12-15 |
| #31 | GW11 scored, GW12 transfers (Raya -> A.Becker, Mbeumo -> Wirtz) and freeze |
| #29 | GW10 frozen (`blind_gw10.json`, snapshot 12) and transfer decision logged: Gibbs-White -> Mbeumo (`lgbm` +5.0 over GW10-12) |
| #27 | GW9 scored (fresh rolling_mean_5 0.446, fpl_ep 0.554, lgbm_xp(ep) 0.454; entry 0.784 / 0.784 / 0.886); task-log.md reduced to next task + improvements |
| #11 | `fpl.model` LightGBM; lgbm_xp captured fraction 0.793 vs fpl_xp 0.618 (2024-25) |
| #12 | `fpl.planner` + `fpl transfers`, glossary, GW8 blind score recorded |
| #14 | `fpl.planbacktest` + `fpl backtest-planner`; zero-`xp` rounds fixed; `ep` as `xp` for `lgbm_xp` live |
| #15 | `fpl blind-score --all` |
| #18 | LightGBM tuning sweep: defaults kept |
| (branch feat/xp-timing) | `xp` timing investigation: `xp` leaks; `xp_prev` leak-free proxy |
| (branch feat/real-replay) | `fpl.replay` + `fpl replay`: real free-transfer / chip history; `fpl transfers` derives `--free` |
| (branch feat/chips-planner) | Chips in the planner: 3xc / bboost / freehit / wildcard in `plan_transfers`, `fpl transfers --chips`, chip policy in the planner backtest (+8-11 pts per chip; timing no better than early) |
| (not merged) | Odds-derived features (1X2, xG, clean sheet): captured 0.400 -> 0.415, noise, reverted |
| (not merged) | Component models + lagged goal/assist/xG rates tried and reverted: no gain vs `lgbm` |
| #17 | `fpl.horizon` per-horizon models (better MAE, no planner gain; opt-in); LightGBM tuning sweep: defaults kept |
| (this PR) | Captain pool: `captain_pool` in `optimize_squad` / `pick_lineup` / `plan_transfers`, `--captain-pool K` (default 10 most owned) in `fpl transfers` / `blind-pick`; `blind-score` prints captain pts vs hindsight and per-predictor `squad` / `squad-cp` rows on the `manual` 15. Backtest (147 GWs, own squad): `lgbm` captain 7.04 -> 7.30 pts / GW |
| (this PR) | GW17 scored (snapshot 36, ceiling 147): fresh rm5 0.340, fpl_ep 0.265, lgbm 0.286, lgbm_xp 0.218; user 51 = XI ceiling (1.000, captain Haaland 12); `lgbm` best MAE 7 / 7 live GWs. GW18 plan (Konsa -> De Cuyper chosen, +4.2 / +12.4 / +16.8 / 0.0) and freeze |
| (this PR) | GW18 scored (snapshot 37; ceiling 163): fresh rm5 0.264, fpl_ep 0.264, lgbm 0.448, lgbm_xp 0.393; user 80 (rank 2.89m -> 2.25m), XI 80 / 96 = 0.833; `lgbm` best MAE 8 / 8 live GWs. GW19 plan with bench boost (Tavernier -> Ødegaard +8.6 / +9.4 / +10.4 / +10.8) and freeze |
| #16 | Planner backtest: selling price + auto-subs, sell-price budget fix; ICT features (no gain) |

How to produce a GW's predictions / lineup / transfers: [running-predictions.md](running-predictions.md).
(A `fpl lineup` / `fpl squad` CLI command would replace the Python snippets there; not built.)

## Next: collect `ep`, then news / fixture-aware chip timing (start here)
Odds features were tried 2026-10-29: captured 0.400 -> 0.415, inside noise, not adopted (decisions.md).
Next task and improvement ideas: [task-log.md](task-log.md). Summary:
1. Chips are modelled (planner + `fpl transfers --chips` + backtest policies). Free hit / wildcard are in
   the season backtest (`--swap-chips`, 2026-10-30): no clear gain over `planner` (+20 / -7 / +3 mean
   points per season for `--chip-min` 0 / 3 / 6). Open: fixture-aware later-GW predictions so chip timing
   can beat "play early"; gain net of normal transfers; selling-price-aware chip squads.
   **`xp` timing was investigated 2026-10-27: vaastav `xp` very likely partly leaks the GW result**
   (decisions.md). Treat `fpl_xp` / `lgbm_xp` / planner absolute numbers as optimistic.
Standing chores (do whenever a GW passes):
- GW9 scored 2026-11-03: fresh `lgbm_xp(ep)` 0.454 vs `fpl_ep` 0.554 vs rolling_mean_5 0.446;
  entry 0.886 / 0.784 / 0.784. Next: the same for GW10 (freeze with `--model` before kickoff, then
  `fpl snapshot`, `fpl blind-score --gw N`, `--all`). Plain `lgbm` is not in the GW9 file.
- GW10 lineup run 2026-11-06 (snapshot 13, GW9 picks, bank 1.7m, no transfer): lgbm 3-5-2, captain Haaland
  (5.62 xp); lgbm_xp(ep) picks Evanilson (5.54) with Haaland 4.44. Frozen 2026-11-06 (`blind-pick --gw 10 --model`, snapshot 13); the user's real team is stored under a
  hand-added `manual` key in `blind_gw10.json` (3-4-3: Raya; Konsa, Calafiori, Van Hecke; Palmer, Rogers,
  Tavernier, Mbeumo; Haaland (C), Calvert-Lewin, Evanilson; bench Muharemović, Davis, Gomez, Bentley).
  `blind-score` reads `manual` since 2026-11-09. `blind-pick` overwrites an existing file: check first.
  Rerun after the user's real transfer (Gibbs-White -> Mbeumo): lgbm 3-5-2 with Mbeumo 5.22 (captain
  Haaland 5.62); lgbm_xp Mbeumo 6.84 (captain Mbeumo). Playing Calvert-Lewin (3-4-3) costs 0.3-0.75 pts.
  Tip: `python -X utf8` is needed to print names like Muharemović on Windows (cp1252 otherwise).
- **GW10 scored 2026-11-09** (snapshot 14, `fpl history` first; hindsight ceiling 148): fresh rolling_mean_5
  81 = 0.547, fpl_ep 69 = 0.466, lgbm_xp(ep) 59 = 0.399. Means over GW8-10 (fresh): rolling_mean_5 0.439
  (n=3), fpl_ep 0.542 (n=3), lgbm_xp(ep) 0.426 (n=2): `ep`-as-`xp` is not beating `fpl_ep`. Per-player
  GW10 (players predicted >= 1.0): MAE 2.13 / 2.22 / 2.18, Spearman 0.327 / 0.317 / 0.245
  (rolling_mean_5 / fpl_ep / lgbm_xp). No `entry` rows for GW10: the frozen file's `entry` is the GW9
  squad; the `manual` team scores 48 / 71 = 0.676. Plain `lgbm` is not in the file.
- **GW11 rerun + frozen 2026-11-20 (snapshot 16, `blind_gw11.json`, all four predictors incl. `lgbm`):**
  same state (GW10 squad, bank 1.6m, 1 free, bench boost). All four models still pick Calvert-Lewin ->
  N.Jackson as the best single transfer (`lgbm` +5.9 over GW11-14, +1.8 for GW11); no hit worth it for
  `lgbm` (+0.3). `fpl_ep` / `lgbm_xp` now like a Haaland hit (`ep_next` 4.0, no injury flag: form only).
  `lgbm` XI after the transfer: Raya; Calafiori, Konsa, Van Hecke; Tavernier, Rogers, Palmer, Mbeumo;
  N.Jackson, Evanilson, Haaland; captain Palmer 5.52 (Haaland 5.3); 53.7 pts. Others captain N.Jackson
  (`fpl_ep`, `lgbm_xp`) or Konsa (`rolling_mean_5`). Add the real team as `manual` once chosen.
  Haaland check (2026-11-20): 2, 2 pts in GW9-10, 9 goals on 7.06 xG, 78.8% owned; fixtures GW11-14 FUL(h,2)
  ARS(a,5) LEE(h,3) BRE(a,4). Single-transfer gains GW11-14 (XI/captain aware): Haaland out is +1.9 (Isak) for
  `lgbm`, +29.2 / +10.4 (N.Jackson) for `fpl_ep` / `rolling_mean_5`, but it competes with Calvert-Lewin ->
  N.Jackson (+5.9 / +33.2 / +18.4). Advice: keep Haaland for FUL at home, revisit before GW12 (Haaland -> Isak).
  Other candidates: Gomez -> Groß +5.0, Calafiori / Muharemović -> Tarkowski +4.3 (`lgbm`); Davis -> Vuskovic
  +13.6 (`rolling_mean_5`; also helps the bench boost).
  **User's GW11 choice:** no transfer (2 free in GW12), captain Haaland, Palmer + Mbeumo start. Stored as
  `manual` in `blind_gw11.json`: 4-4-2 Raya; Konsa, Van Hecke, Calafiori, Muharemović; Tavernier, Rogers,
  Palmer, Mbeumo; Haaland (C), Evanilson (V); bench Gomez, Calvert-Lewin, Davis, Bentley.
  Tavernier -> Groß checked 2026-11-20 (GW11-14 gain): `lgbm` +3.0, `fpl_ep` -5.2, `rolling_mean_5` -3.2,
  `lgbm_xp` -5.8: not recommended. Calvert-Lewin -> N.Jackson stays the GW12 priority (+5.9 / +33.2 / +18.4 / +32.4).
- **GW11 scored 2026-11-25** (snapshot 17, `fpl history`, `fpl entry`; ceiling 154): fresh rolling_mean_5
  27 = 0.175, fpl_ep 55 = 0.357, lgbm 40 = 0.260 (first live `lgbm`), lgbm_xp(ep) 58 = 0.377. Means (fresh):
  rolling_mean_5 0.373 (n=4), fpl_ep 0.496 (n=4), lgbm_xp(ep) 0.410 (n=3), lgbm 0.260 (n=1). Per-player:
  `lgbm` best (MAE 2.12, Spearman 0.328). User 44 pts (= FPL), 44 / 54 = 0.815; real XI was 3-4-3 with
  Calvert-Lewin (9) starting, Mbeumo vice, Muharemović benched: the hand-added `manual` key was wrong
  (ids 301 / 359 are a different Palmer / Gomez) and was rebuilt from `entry_picks`. Holding Calvert-Lewin
  beat N.Jackson by 7 in GW11; Mbeumo vs Gibbs-White is -4 after two GWs.
- **GW12 plan 2026-11-25** (snapshot 17, 2 free, bank 1.6m): models split (`lgbm` Raya + Calafiori -> A.Becker +
  Gabriel +10.5; `ep` / form models Mbeumo -> Wirtz). Recommended Raya + Mbeumo -> A.Becker + Wirtz: positive
  under all four (+6.4 / +37.6 / +14.0 / +33.6), ~2.6m left, fixes Raya's injury (50%). Details:
  model-scoreboard.md section 4. **Done 2026-11-27:** user made Raya -> A.Becker, Mbeumo -> Wirtz (both free);
  GW12 frozen (snapshot 20, `blind_gw12.json`, all four predictors). After the deadline: rebuild `manual` from
  `entry_picks` (`fpl entry`), then after GW12 `fpl snapshot`, `fpl history`, `fpl blind-score --gw 12`.
- **GW12 scored 2026-11-30** (snapshot 21; ceiling 165; `manual` rebuilt from `entry_picks`): fresh
  rolling_mean_5 52 = 0.315, fpl_ep 61 = 0.370, lgbm 54 = 0.327, lgbm_xp(ep) 45 = 0.273. Means (fresh): 0.362 /
  0.471 / 0.294 (n=2) / 0.375 (n=4). Per-player `lgbm` best again (MAE 2.06, Spearman 0.348). User 62 (captain
  Wirtz 7), 62 / 81 = 0.765, rank 1.61m -> 1.23m; models on the same 15: 0.765 / 0.753 / 0.790 / 0.778. Ledger:
  Gibbs-White -> Mbeumo final -16 over GW10-12; holding Calvert-Lewin +12 vs N.Jackson; GW12 transfers +7.
- **GW13 plan 2026-11-30** (snapshot 21, 1 free, bank 2.5m, first kickoff 2026-12-01 20:00 UTC): recommended
  Davis -> Hill (+4.5 / +16.4 / +16.0 / +5.2, positive under all four), captain Wirtz; no hit pays under `lgbm`.
  **User made Davis -> Hill (2026-11-30).** XI advice: 4-3-3 A.Becker; Hill, Van Hecke, Konsa, Muharemović;
  Wirtz (C), Tavernier, Rogers; Evanilson (V), Haaland, Calvert-Lewin; bench Palmer, Gomez, Calafiori (`lgbm`
  alone starts Palmer for Muharemović). Frozen to `blind_gw13.json` (snapshot 21). Details: model-scoreboard.md section 4. Next: rerun `fpl snapshot`
  and `blind-pick --gw 13 --model` before the deadline if news moves; after the deadline `fpl entry` + `manual`.
- **GW13 scored 2026-12-04** (snapshot 24; ceiling 132; `manual` from `entry_picks`): fresh rolling_mean_5 48 = 0.364,
  fpl_ep 46 = 0.348, lgbm 76 = 0.576, lgbm_xp 32 = 0.242. User 46 (captain Haaland 8; Wirtz 10 was the best captain),
  XI 45 / 50 = 0.900; models on the user's 15: 0.920 / 0.940 / 0.940 / 0.740. Per-player `lgbm` MAE 1.86, Spearman 0.227
  (best for the third GW). Davis -> Hill +7 in GW13. `blind-score` needs every fixture `finished`, which lags ~1 day.
- **GW14 plan 2026-12-04** (snapshot 24, 1 free, bank 0.8m, first kickoff 2026-12-05 12:30): recommended
  Palmer -> Gibbs-White (+7.0 / +16.8 / +8.0 / +7.0, positive under all four; no hit beats it under `lgbm`). Frozen to
  `blind_gw14.json`. **User made Palmer -> Gibbs-White (2026-12-04)**; Barnes considered and passed on. XI advice:
  3-4-3 A.Becker; Hill, Muharemović, Van Hecke; Tavernier, Rogers, Wirtz, Gibbs-White; Evanilson, Calvert-Lewin,
  Haaland; bench Bentley, Konsa, Calafiori, Gomez; captain Wirtz (vice Gibbs-White). Details: model-scoreboard.md
  section 4. Next: after the deadline `fpl entry` + `manual`.
- **GW14 scored 2026-12-07** (snapshot 25; ceiling 157; `manual` from `entry_picks`): fresh rolling_mean_5 39 = 0.248,
  fpl_ep 38 = 0.242, lgbm 57 = 0.363, lgbm_xp 68 = 0.433. Means GW11-14 (all four): 0.276 / 0.329 / 0.382 / 0.331. User 47
  (captain Haaland 6; Calvert-Lewin 13 was the best captain), XI 47 / 57 = 0.825; models on the user's 15: 0.754 / 0.754 /
  0.772 / 0.789. Per-player MAE 2.33 / 2.39 / 2.10 / 2.09, Spearman 0.286 / 0.243 / 0.252 / 0.291. Ledger: Calvert-Lewin
  hold +24 final (GW11-14); Gibbs-White 3 vs Palmer 5; Hill, A.Becker, Wirtz level with the players sold.
- **GW15 plan 2026-12-08** (snapshot 26, 1 free, bank 2.4m, first kickoff 2026-12-12 15:00): recommended Gomez ->
  Barnes (+3.7 / +20.8 / +12.0 / +8.3, positive under all four; bank 1.0). `lgbm`'s own top lines (Gabriel) are
  unaffordable at real selling prices. Cunha, Groß, De Cuyper, Vuskovic also checked (all below it). **User made
  Gomez -> Barnes (2026-12-11)**; GW15 frozen (snapshot 29, `blind_gw15.json`, all four). XI advice: 3-4-3 A.Becker;
  Hill, Muharemović, Van Hecke; Wirtz, Barnes, Gibbs-White, Tavernier (Rogers for `lgbm`); Evanilson, Calvert-Lewin,
  Haaland; captain Wirtz (Haaland for `lgbm`). Details: model-scoreboard.md section 4.
- **GW15 scored 2026-12-15** (snapshot 30; ceiling 157; `manual` from `entry_picks`): fresh rolling_mean_5 47 = 0.299,
  fpl_ep 47 = 0.299, lgbm 50 = 0.318, lgbm_xp 39 = 0.248. Means GW11-15 (all four): 0.280 / 0.323 / 0.369 / 0.315. User 50
  (captain Wirtz 3; Rogers 10 on the bench was the best captain), XI 50 / 65 = 0.769; models on the user's 15: 0.692 /
  0.692 / 0.862 / 0.692 (`lgbm` captained Haaland, started Rogers). Per-player MAE 2.39 / 2.41 / 2.20 / 2.44, Spearman
  0.348 / 0.311 / 0.327 / 0.237. Ledger: Raya + Mbeumo -> A.Becker + Wirtz final +14 (GW12-15); Hill +14 running;
  Gibbs-White -7 running (Palmer 7); Barnes 3 vs Gomez 11 (-8). Overall rank 1.35m -> 1.77m.
- **GW16 plan 2026-12-15** (snapshot 31, 1 free, bank 1.0m, first kickoff 2026-12-19 12:30): recommended Van Hecke ->
  Kayode (+3.3 / +11.2 / +8.8 / +10.9, positive under all four; bank 1.6). No hit beats it under every model. Captain:
  `lgbm` Gibbs-White, `ep` models Barnes / Wirtz. Rerun 2026-12-17 (snapshot 32, Calvert-Lewin 75%): unchanged; no -4 pair beats it under all four.
  **User chose Van Hecke -> Kayode (2026-12-17).** GW16 frozen 2026-12-17 (snapshot 33, `blind_gw16.json`, all four;
  squad in the file = GW15 picks). XI advice (`lgbm`): A.Becker; Hill, Muharemović, Kayode; Gibbs-White (C), Rogers, Wirtz,
  Tavernier, Barnes; Haaland (V), Evanilson; bench Calvert-Lewin (75%), Calafiori, Konsa, Bentley. `ep` models / `lgbm_xp`:
  captain Wirtz, start Calvert-Lewin (`ep`) over Evanilson. Details: model-scoreboard.md section 4.
- **GW16 scored 2026-12-22** (snapshot 35; ceiling 162; `manual` from `entry_picks`): fresh rolling_mean_5 60 = 0.370,
  fpl_ep 64 = 0.395, lgbm 53 = 0.327, lgbm_xp 34 = 0.210. Means GW11-16 (all four): 0.295 / 0.335 / 0.362 / 0.297. User 62
  (followed `lgbm`'s XI: captain Gibbs-White 2, Calvert-Lewin 11 benched; Barnes 18 was the best captain), XI 62 / 88 = 0.705;
  models on the user's 15: 0.852 / 0.852 / 0.705 / 0.750. Per-player MAE 2.21 / 2.18 / 2.05 / 2.32, Spearman 0.347 / 0.363 /
  0.429 / 0.253 (`lgbm` best live Spearman yet). Rank 1.77m -> 2.41m. Ledger: Hill vs Davis final +18 (GW13-16); Gibbs-White
  -5 running; Barnes -6 running; Kayode 0 vs Van Hecke 3 (-3). Captain record GW11-16 on the user's squad: `lgbm` 32,
  `fpl_ep` 29, user 28, hindsight 70 (see model-scoreboard.md section 2).
- **GW17 plan 2026-12-22** (snapshot 35, 1 free, bank 1.6m, first kickoff 2026-12-26 12:30): recommended Calafiori ->
  Hall, **chosen by the user 2026-12-23** (+5.2 / +10.4 / +10.4 / +6.1, positive under all four; bank 1.9). No -4 pair beats it under every model. Captain:
  `lgbm` + pool Rogers, `ep` models Haaland, `lgbm_xp` Wirtz; advised Haaland (three of four models' top pool pick, 90 min
  and 6+ pts in each of GW12-16). Frozen to `blind_gw17.json`. Details: model-scoreboard.md section 4.
- **GW17 scored 2026-12-28** (snapshot 36; ceiling 147; `manual` from `entry_picks`): fresh rolling_mean_5 50 = 0.340,
  fpl_ep 39 = 0.265, lgbm 42 = 0.286, lgbm_xp 32 = 0.218. Means GW11-17 (all four): 0.302 / 0.325 / 0.351 / 0.286. User 51 (captain
  Haaland 12, as advised), XI 51 / 51 = 1.000; models on the user's 15: 0.784 / 0.784 / 0.804 / 0.706 (own captains Barnes / Wirtz,
  1-2 pts). Per-player MAE 2.31 / 2.29 / 2.11 / 2.29, Spearman 0.180 / 0.195 / 0.302 / 0.138. Rank 2.41m -> 2.89m. Ledger: Gibbs-White
  vs Palmer final -9 (GW14-17); Barnes -6 running; Kayode -6 running; Hall +1 running (De Cuyper, the rejected alternative, 10).
- **GW18 plan 2026-12-28** (snapshot 36, 1 free, bank 1.9m, first kickoff 2026-12-29 19:30; GW19 starts 2027-01-01): no single
  line clears +2 under all four. Recommended Konsa -> De Cuyper (+4.2 / +12.4 / +16.8 / 0.0, bank 0.6; Konsa 0 min in three of
  GW13-17), **chosen by the user 2026-12-28**; alternative (not taken): roll to 2 free for GW19. Captain: Haaland (`ep` models 9.0; `lgbm` + pool Rogers 4.9). Frozen to
  `blind_gw18.json`. Details: model-scoreboard.md section 4.
- **GW18 scored 2026-12-31** (snapshot 37; ceiling 163; `manual` from `entry_picks`): fresh rolling_mean_5 43 = 0.264, fpl_ep 43 = 0.264,
  lgbm 73 = 0.448, lgbm_xp 64 = 0.393. Means GW11-18 (all four): 0.297 / 0.318 / 0.363 / 0.299. User 80 (captain Haaland 2; Rogers 16 was
  the best captain), XI 80 / 96 = 0.833; models on the user's 15: 0.833 / 0.750 / 0.760 / 0.667. Per-player MAE 2.49 / 2.41 / 2.10 / 2.38,
  Spearman 0.158 / 0.198 / 0.353 / 0.127. Rank 2.89m -> 2.25m. Ledger: Gomez -> Barnes final +6 (GW15-18); Kayode -7 running; Hall +4
  running; De Cuyper +1 running (Thiago, rejected for Evanilson, 15).
- **GW19 plan 2026-12-31** (snapshot 37, 1 free, bank 0.6m, **bench boost in GW19**, the last first-half chip; first kickoff 2027-01-01
  20:00): recommended Tavernier -> Ødegaard (+8.6 / +9.4 / +10.4 / +10.8, positive under all four and `lgbm`'s top single; bank 0.0),
  **chosen by the user 2026-12-31**; Hill kept. User-raised Thiago, João Pedro, Rashford, B.Fernandes, Bogle all checked and rejected
  (ledger row 19).
  Optional -4: + Hill -> Hume (+8.5 / +13.6 / +18.5 / +22.5 net; -0.2 vs the single under `lgbm`; Hill `d` 75%). Bentley is a dead
  bench-boost slot (no affordable starting keeper). Captain Haaland under all four (pool). Frozen to `blind_gw19.json`. Details:
  model-scoreboard.md section 4.
- GW11 run 2026-11-09 (snapshot 15): squad = GW10
  picks, bank 1.6m, 1 free, bench boost left, no blank / double GWs in the schedule. Calvert-Lewin ->
  N.Jackson is the best single transfer for `lgbm` (+5.9), `fpl_ep` and `rolling_mean_5`; no hit is worth
  it (`lgbm` 2 transfers +0.3 net). Details and captains: model-scoreboard.md section 4. Freeze with
  `fpl blind-pick --gw 11 --model` close to the deadline (fresh injury news), after `fpl snapshot`. User's real GW10 team
  (`manual`): 48 pts (matches the FPL total), 18 on the bench (Muharemović 10, Gomez 9, Davis -1);
  Haaland (C) 2 pts, Mbeumo 2, Calvert-Lewin 2, Palmer 2; Evanilson 9, Konsa 8. Overall rank 1.93m.
- Log `ep` every GW: `fpl snapshot` before each deadline, `fpl blind-pick --gw N --model` (before
  kickoffs; `--model` freezes `lgbm` + `lgbm_xp(ep)` since 2026-11-09, GW8-10 files have no `lgbm`), `fpl transfers`, then `fpl blind-score --gw N`. No `ep` history exists yet, so the
  `ep`-as-`xp` decision rests on one gameweek (GW8).
Still open from the planner-realism task (selling price and auto-subs DONE, small effect):
verifying `xp` timing (absolute backtest points of 74-83/GW are optimistic). Real free-transfer/chip
history and the squad replay are done (2026-10-28).

## Later
- **Match odds:** ingested 2026-10-29 (`fpl import-odds`, table `match_odds`, 11 seasons). Features
  (win / draw / loss probability, xG from Over/Under + handicap, clean-sheet probability) tried: mean
  captured +0.015, within noise, reverted. Odds for upcoming GWs are still missing, so no live use.
- Multi-step transfer plans, live selling prices from `entry` data (the backtest already models them).
- Lagged goal / assist / xG features and component models: tried 2026-10-28, no gain, code reverted.
  ICT done 2026-10-27: no gain. Untried: availability news as a feature (needs a stored history of
  `chance_of_playing`; snapshots have it from now on), RF / Ridge baselines, ensemble.
- Differentials, explorer.
- Fix mid-season-mover team features (see data.md).
- Tried 2026-10-29, no gain, reverted: clean-sheet and venue-split (home / away) opponent features.
  The model is limited by missing news, not by fixture context; a fixture-difficulty rating from
  the FPL `fixtures` difficulty field (`fixture_snapshots`) is untried.

## Open questions
Answered 2026-10-29 (decisions.md / data.md): DGW `xp` is the round total repeated per fixture row (harness fixed);
`ep_this` is `ep_next` with this-round availability, not a separate forecast; vaastav lags ~2.5 weeks in
batches (GW6 on 2026-10-29).
- How much of `xp`'s backtest value is leak? After the DGW fix `lgbm_xp` captures 0.87-0.88 vs 0.38-0.42
  leak-free (`lgbm`, `lgbm_xp_prev`). Live `ep` vs backtest `xp` are close over 2 GWs; needs more GWs of `ep`.
- (Defaults now leak-free `lgbm`, 2026-10-29.) Does `ep` as `xp` hold up beyond GW8? One gameweek: lgbm_xp(ep) 0.828 vs fpl_ep 0.566. Needs the `ep`
  history from the standing chores.
