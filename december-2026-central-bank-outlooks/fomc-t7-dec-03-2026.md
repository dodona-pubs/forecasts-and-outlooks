# Dodona Forecast: FOMC December 2026, T-7 (fomc-2026-12-09)

**Decision:** 2026-12-09, FOMC statement at 19:00 UTC.
The December 2026 campaign seals at **T-14, T-7, T-2 and T-1**, each published as its own file; T-1 is the probation's S seal.
**A sealed forecast, write-once, scored after the announcement and never revised.** This note renders ONE seal made before the
announcement. The artifact (the full exact-rational distribution, the reasoning chain, and the store and config identity) stays on
the production store. The SHA-256 below commits to its bytes. This file is never edited: each later seal and the result are
published as separate files.

---

## Seals

| Horizon | Evidence cutoff (UTC) | Written (UTC) | Code (fe-cb) | Modal | Ease | Hold | Tighten |
|---|---|---|---|---|---|---|---|
| T-7 | 2026-12-03 01:00 | 2026-12-03 01:56 | 2.17.0 | **hike-25** | 2.2% | 5.6% | 92.2% |

## Full distribution (T-7)

| Outcome | T-7 |
|---|---|
| cut-75 | 0.6% |
| cut-50 | 0.6% |
| cut-25 | 0.9% |
| hold | 5.6% |
| hike-25 | **55.3%** |
| hike-50 | 18.5% |
| hike-75 | 18.5% |

## Artifacts (SHA-256 of the sealed file)

| Seal | Path on the production store | SHA-256 | Bytes |
|---|---|---|---|
| T-7 | `results/campaign-2026-12/fomc-2026-12-09/T-7.ddn` | `688e6466ecbb26061fd4e1417fbcc4d80d735eb2f6e35634a0830f8f3ae635ce` | 157,011 |

## Notes (declared)

- The press read is the STANDING reader. The press-reading rule (MILESTONE_1.4.44) is not adopted before the December seals: its known
  misreadings (a)–(d) and the anticipation-phrasing coverage gap apply.
- **Horizon.** This is a T-7 forecast. The T-7 board was measured on 2026-11-27 (MILESTONE_1.4.52's A/B, its
  OFF arm: fe-cb 2.16.0, the code deployed then, plus that milestone's switch, held off; every board at one pin, 2026-11-28T01:34:23Z): base 121/140
  and base-marquee 7/9; forward 14/16; marquees 21/25 (missed: boj-2024-03-19, ecb-2026-06-11, fomc-2024-09-18 and fomc-2026-10-28);
  135/156 beside. The same run scored T-1 at 125/140 and 7/9; 16/16; 23/25. That horizon board also moves each earlier decision's history
  to T-7 (AUDIT H-07, open), so a real T-7 seal can differ from its board row: these are paired figures, not an exact accuracy for this
  seal.
  This seal is made by fe-cb 2.17.0, deployed 2026-11-30 (MILESTONE_1.4.49 R1: it adds a watch on Wikidata's recent changes, which
  the forecast path does not read). A pre-registered A/B on 2026-11-30 found the T-1 boards of 2.16.0 and 2.17.0 identical in every
  row (125/140 and 7/9; 16/16; 23/25). The T-7 board was not re-run on 2.17.0.
- **The press term at T-7.** A press verdict multiplies the odds of its direction by 28 (MILESTONE_1.4.24: of the 28 base decisions whose
  T-1 press window gave a verdict, 27 matched the decision's direction; in-sample). At T-7 it was measured (MILESTONE_1.4.51,
  pre-registered, run on 2026-11-25): of the 16 base decisions whose press window closing at T-7 gave a verdict, 13 matched. The same
  estimator gives a ratio of 7, not 28. In-sample.
  - By bank at T-7: the FOMC gave 9 verdicts, of which 6 matched; the ECB 4 and the BoE 3, all matched. BoJ windows gave none.
  - Out of sample (the 2026 forward decisions, reported, never used in a ratio): 11 verdicts at T-7, 10 matched. The miss was the October
    2026 FOMC decision: the press verdict was tighten and the decision was a hold.
  - **This seal applies 28 at T-7.** The horizon versions (7 at T-2 to T-7, 6 at T-8 and beyond) were tested in MILESTONE_1.4.52's
    pre-registered A/B on 2026-11-27 and NOT adopted: on the out-of-sample forwards they scored 13/16 at T-7 against 14/16, and 14/16 at
    T-2 against 16/16, and better at no horizon. Their one base gain at T-7 was in-sample. The deployed code applies 28 at every rung.
- **Where the call comes from.** In the outlook cut off 2026-12-02 01:00 UTC, the committee read (12 voters weighted by their vote
  histories) was hold at every committee stage: 47.4% from the weighted sum, 50.8% after the pace steps. The press consensus for a tighten,
  at ratio 28, moved it to tighten, 92.2%. The unrouted macro path also called tighten. The sealed file's reasoning chain records the same
  stages at this seal's cutoff. In that outlook one priced source, the New York Fed's primary dealer survey, failed to refresh (a connection
  error) and was read at its last admitted value.
- Third-party press: the GDELT GKG rolling carrier (deployed 2026-11-10 in 1.4.40; the FOMC/ECB matcher, 1.4.6's control).
- The record pass and the press calibration read FOMC history whose GDELT coverage is NOT uniform: no GKG press for 2021, 2023-03 → 2024-05,
  or 2026-01 → 08 (MILESTONE_1.4.45). The 2022–2024 GDELT corpus (v57) is derived and measured but NOT served.
- Documents are derived hourly by the bake's derive step (1.4.40, from 2026-11-10). The seal reads what was derived before its cutoff.
- Since 2026-11-15 every daily market feed is stamped at its source's FIRST posting (AUDIT H-14; the T-bill closes, for example, post the
  next business day at 16:17 Central). Since 2026-11-20 macro releases are stamped at their publisher's release record (AUDIT H-15). The seal
  records both switches.
- The market-route licence's bill-curve slope (3-month minus 1-month) was missing from every FOMC read between 2026-11-15 and the fe-cb
  2.14.2 deploy on 2026-11-22 (AUDIT H-27: after the H-14 restamp the two series were paired by publication second). It has been read
  since that deploy. No board call depended on it: no call changed in either A/B.
- A member's evidence is read only inside the member's term (AUDIT H-26 Part A, fe-cb 2.16.0, deployed 2026-11-23). When measured on
  2026-11-23, no FOMC member's served evidence predated the member's term in any case. Title attribution can still read a
  NAMESAKE headline as a member inside a term. That fix (H-26 Part B) is measured by 12-04 and is NOT in this seal.
- The FOMC vote record is current through the 2026-10-28 decision (written 2026-11-21). From 2026-11-22 a vote pass is scheduled daily
  (12:47 Pacific); it runs only if the server is awake then, and when checked on 2026-11-29 it had run on 11-22, 11-24 and 11-25 only. From
  2026-11-29 an hourly catch-up runs the pass whenever none has completed in the previous 26 hours. No FOMC decision was announced between
  2026-10-28 and this seal's cutoff, so no vote is missing.
- The institutional setting (the US executive's pressure and its appointments) is shown at weight 0 (MILESTONE_1.4.21 / 1.4.48). It
  changes no forecast.
- Code: fe-cb as the table states, recorded in the seal; derive v67. Both are checked against the seal's own config when this note is
  written.
- Everything consumed was knowable at the seal's cutoff. Market prices enter only as regulated or official priced sources.
- Scoring is by direction (ease / hold / tighten) against the announced decision.
