# Task log: next task and improvements

Forward-looking only. Finished work lives in [status.md](status.md) (Done table, one line per PR) and
[decisions.md](decisions.md) (conclusions and numbers). The long per-task entries up to 2026-11-03 were
removed on 2026-11-04; recover them with `git log -p -- docs/wiki/task-log.md` (last full version: commit
`55b5c13`, plus the GW9 notes below).

## Next task: collect `ep`, then news / fixture-aware chip timing
Start from `main`; read `status.md`, `glossary.md`, `decisions.md`.
1. **Every GW (standing chore):** `fpl snapshot` before the deadline, `fpl blind-pick --gw N --model`
   (always `--model`: it adds `lgbm` and `lgbm_xp(ep)`), then record scores and transfers in
   `model-scoreboard.md`, before the first kickoff (add the user's squad as `entry`, see below), `fpl transfers --gw N`; after
   the GW `fpl snapshot`, `fpl blind-score --gw N` and `--all`. Record the numbers in `status.md`. The live
   `ep` history is the only clean test of the `xp` / `ep`-as-`xp` question; GW8-9 exist so far.
2. **GW18 scored 2026-12-31; GW19 planned + frozen 2026-12-31** (snapshot 37; user chose Tavernier -> Ødegaard with the bench
   boost in GW19, ledger row 19; squad in the frozen file = GW18 picks). Next: after the GW19 deadline `fpl entry` + `manual` from
   `entry_picks` GW19 into `blind_gw19.json` (check `active_chip` = bboost; `blind-score` scores XI + captain only, so note the bench
   points by hand), then score. Ledger rows still open: Kayode vs Van Hecke (ends GW19), Hall vs Calafiori (ends GW20), De Cuyper vs
   Konsa (ends GW21), the GW19 move (ends GW22). From GW20 all four chips are back (second half, `fpl.replay.HALVES`): plan them with
   `fpl transfers --chips --horizon 6`.
3. **Captain pool, adopted 2026-12-22** (decisions.md "Captaincy"; default 10 most owned in `fpl transfers` and
   `blind-pick`). Track `squad` vs `squad-cp` captain points in `blind-score --all` each GW; revisit around GW26 (the
   pool hurt `fpl_ep` live GW10-16). Idea: rank the pool by ownership among players priced >= 7.0m to drop cheap
   enablers (untested). Transfers since GW14 were "best minimum" picks with
   predicted gains of +3-7 over 4 GWs, inside noise: consider rolling the free transfer unless a line clears ~+8 under `lgbm`.

## Current-GW notes (GW10-12, run 2026-11-03, squad = GW9 picks, bank 1.7, 1 free, bench boost left)
- `lgbm` (default): hold 150.7; best 1 transfer Gibbs-White -> Mbeumo 155.7 (+5.0); 2 transfers 155.3;
  3 transfers 154.1. Captain GW10 Haaland.
- `fpl_ep`: hold 232.5; Calvert-Lewin -> N.Jackson 244.5 (+12.0); best 3 transfers 253.0 (two hits, +3.5
  over 2). Captain Konsa. Totals run ~80 above `lgbm` (flat `ep`), compare differences only.
- `lgbm_xp`: Davis -> De Cuyper 181.2, best 3 transfers 200.4 (+49.5): not credible.
- No transfer is shared by `lgbm` and `fpl_ep`. Tiebreaker not done yet: fixtures for Mbeumo, Gibbs-White,
  N.Jackson, Calvert-Lewin over GW10-12 (the horizon ignores fixture difficulty).
- Gabriel (ARS DEF, 8.0m): `lgbm` 13.1 over GW10-12 (rank 6), `fpl_ep` 24.6 (rank 4), `lgbm_xp` 11.3
  (rank 40). Not affordable with 1.7 bank in any single defender swap (nearest: Calafiori, 0.4m short), and
  no planner line picks him. Arsenal FDR GW10-12: 2 / 3 / 4. Idea: free bank with a downgrade, then
  Calafiori -> Gabriel without a hit.
- Rerun 2026-11-05 (snapshot 12): plans unchanged. Fixtures GW10-12 (FDR): Mbeumo H3 A4 H3, form 4.8;
  Gibbs-White H4 A4 H4, form 1.5, so `lgbm`'s Gibbs-White -> Mbeumo is fixture-supported. N.Jackson 3/2/2
  (form 8.2, status `a`, chance None) also looks good; Calvert-Lewin 3/4/2, form 3.8. GW10 frozen to
  `blind_gw10.json` with `--model` (plain `lgbm` still not in the file).
- **Decision 2026-11-05: the user takes Gibbs-White -> Mbeumo with the GW10 free transfer** (made in the
  FPL app; it shows in `entry_picks` only after the GW10 deadline, so GW10 `blind-pick` used the GW9 squad).
  Comparisons behind it (`lgbm` GW10-12 / GW10-15, FDR GW10-15):
  - Mbeumo MUN MID 7.9m: 15.4 / 30.8, FDR 3 4 3 3 2 2. N.Jackson AVL FWD 7.0m: 12.1 / 24.4, FDR 3 2 2 3 2 2
    (easier run, but a FWD so he only competes with Calvert-Lewin; `fpl_ep` gives him a flat 8.2 per GW).
  - Calvert-Lewin LEE FWD 6.1m: 11.5 / 22.5 vs Gibbs-White NFO MID 7.8m: 9.6 / 19.1, FDR 4 4 4 2 4 3,
    form 1.5: Gibbs-White is the one to sell, Calvert-Lewin stays.
  - Gross BHA MID 6.2m: 10.5 / 21.3, FDR 3 2 3 4 2 3; frees 1.6m (bank 3.3m) but ~5 pts behind Mbeumo.
    Route for later: Gross now, then Calafiori -> Gabriel (+2.1m) needs a hit this week or a free transfer
    next week.
  - Defenders for Davis (4.0m, form 1.0, `lgbm` 7.0): Vuskovic 5.2m 11.8, De Cuyper 5.4m 11.4 (same BHA
    fixtures, FDR 3 2 3); each about +4-5 over GW10-12. Candidate for the GW11 free transfer.
- GW9 blind-score (2026-11-03): see `status.md`. Plain `lgbm` was not in the GW9 freeze, so it is unscored.

## Improvements to consider (none started)
Model
- **Availability news as a trained feature:** snapshots hold `chance_of_playing_next_round` only from GW8;
  today it is a live multiplier on GW1 of `lgbm` / `rolling_mean_5`. Train on it once many GWs are stored.
- **Model trained on stored live `ep`** (`lgbm_ep`): needs many GWs of snapshots; vaastav has no clean
  historical `ep` (its `xp` / `xP{N}` files leak the GW result).
- **Fixture-aware later-GW predictions:** horizon > 1 is persistence x fixture count and ignores
  difficulty; a rating from `fixture_snapshots` difficulty fields is untried.
- Untried baselines: RF / Ridge, an ensemble. Odds features were no gain (+0.015, noise); if revisited:
  odds-only training from 2019-20, Poisson solve for xG instead of the linear Over/Under approximation.
  Live odds for upcoming GWs are not available until a few days before kickoff (check
  football-data `fixtures.csv`).
- Fix mid-season-mover team features (see `data.md`).
Planner / chips
- Chip timing: fixture-aware predictions so timing can beat "play early"; gain net of normal transfers;
  selling-price-aware chip squads. **No blank or double gameweeks exist yet** (every team plays once in
  each of the 38 GWs in snapshot 9); re-check after each snapshot before planning bench boost.
- Multi-step transfer plans; live selling prices from `entry` data (the backtest already models them). **Priority:**
  in GW15 `fpl transfers` (`now_cost`) proposed `lgbm` lines 0.1-0.4m unaffordable at real selling prices; compute
  `sell_prices` from `entry_transfers` + first `element_history` value and pass them to `plan_transfers`.
- The planner backtest was not rerun after the DGW `xp` fix; absolute totals stay optimistic.
Tooling
- `fpl lineup` / `fpl squad` CLI command to replace the Python snippets in `running-predictions.md`.
- `blind-pick` cannot see a transfer not yet stored (no GW N picks until the deadline passes); add the
  user's squad to `entry` by hand, or let `blind-pick` take an explicit squad.
- `blind-score` / `blind-pick`: build `manual` from `entry_picks` automatically once the deadline has
  passed (the GW11 hand entry had wrong ids). Also check `manual` ids against the frozen snapshot.
- Differentials and explorer (original scope).

## Open questions
- Does `ep`-as-`xp` (`lgbm_xp(ep)`) beat `fpl_ep` and `lgbm` over several GWs? GW8 0.828 vs 0.566 (fresh,
  different computation); GW9 fresh 0.454 vs 0.554; GW10 0.399 vs 0.466 (and rolling_mean_5 0.547); GW11 0.377 vs 0.357 (`lgbm` 0.260); GW12 0.273 vs 0.370 (`lgbm` 0.327); GW13 0.242 vs 0.348 (`lgbm` 0.576); GW14 0.433 vs 0.242 (`lgbm` 0.363).
  Four of six scored GWs (GW9-14) lose to `fpl_ep`; GW11-14 means 0.331 vs 0.329 (`lgbm` 0.382); needs more GWs.
- After `fpl entry` on 2026-10-30, `entry_transfers` had no GW9 row although the Pedro -> Evanilson
  transfer was made; unverified whether the public endpoint only lists transfers after the deadline.
