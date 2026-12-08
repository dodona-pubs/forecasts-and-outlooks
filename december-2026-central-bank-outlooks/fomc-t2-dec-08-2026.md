# Dodona Forecast: FOMC December 2026, T-2 (fomc-2026-12-09)

**Decision:** 2026-12-09, FOMC statement at 19:00 UTC.
**A sealed forecast, write-once, scored after the announcement and never revised.** This note renders ONE seal made before the
announcement. The artifact (the full exact-rational distribution, the reasoning chain, and the store and config identity) stays on
the production store. The SHA-256 below commits to its bytes. This file is never edited: each later seal and the result are
published as separate files.

---

## Seals

| Horizon | Evidence cutoff (UTC) | Written (UTC) | Code (fe-cb) | Modal | Ease | Hold | Tighten |
|---|---|---|---|---|---|---|---|
| T-2 | 2026-12-08 01:00 | 2026-12-08 01:55 | 2.24.2 | **hike-25** | 2.1% | 5.6% | 92.3% |

## Full distribution (T-2)

| Outcome | T-2 |
|---|---|
| cut-75 | 0.6% |
| cut-50 | 0.6% |
| cut-25 | 0.9% |
| hold | 5.6% |
| hike-25 | **55.5%** |
| hike-50 | 18.4% |
| hike-75 | 18.4% |

**Priced legs:** every leg refreshed at this seal.

## Artifacts (SHA-256 of the sealed file)

| Seal | Path on the production store | SHA-256 | Bytes |
|---|---|---|---|
| T-2 | `results/campaign-2026-12/fomc-2026-12-09/T-2.ddn` | `e9cfb9ffe1aaf4150cbc8d31a78731142c74dfda85491020a5482e7777e7c421` | 165,543 |

## Notes (declared)

- The press read is the STANDING reader. The press-reading rule (MILESTONE_1.4.44) is not adopted before the December seals: its known
  misreadings (a)–(d) and the anticipation-phrasing coverage gap apply.
- **Horizon.** This is a T-2 forecast. The T-2 board was measured on 2026-11-27 (MILESTONE_1.4.52's A/B, its OFF arm: fe-cb 2.16.0, the
  code deployed then, plus that milestone's switch, held off; every board at one pin, 2026-11-28T01:34:23Z): base 125/140 and
  base-marquee 7/9; forward 16/16; marquees 23/25 (missed: boj-2024-03-19 and fomc-2024-09-18); 141/156 beside. The same run scored T-1
  identically. That horizon board also moves each earlier decision's history to T-2 (AUDIT H-07, open), so a real T-2 seal can differ from
  its board row: these are paired figures, not an exact accuracy for this seal.
  This seal is made by fe-cb 2.24.2 (thornhill 1.52.1), deployed 2026-12-06T21:32:53Z, derive v68. Since the 2.16.0 board, every deploy
  through 2.24.0 was gated on the T-1 board against the code it replaced: 0 of 156 rows differed by full text, and every gated board read
  125/140 and 7/9; 16/16; 23/25, the same misses. 2.18.0 (derive v68) adds recorded fields to the derive manifest and derives the same
  content. 2.19.1, 2.24.1 and 2.24.2 change only shell, census and acquisition code, no derive and nothing the forecast path reads, so
  they are board-inert by construction. The T-2 board was not re-run after 2.16.0.
- **The press term at T-2.** A press verdict multiplies the odds of its direction by 28 (MILESTONE_1.4.24: of the 28 base decisions whose
  T-1 press window gave a verdict, 27 matched the decision's direction; in-sample). At T-2 it was measured but registered as reported only
  (MILESTONE_1.4.51, run on 2026-11-25): of the 25 base decisions whose press window closing at T-2 gave a verdict, 24 matched, a ratio of
  25 by the same estimator. In-sample.
  - By bank at T-2: the FOMC gave 9 verdicts, of which 8 matched; the ECB 8, the BoE 5 and the BoJ 3, all matched.
  - Out of sample: 14 of the 16 forward decisions' T-2 windows gave a verdict (reported, never used in a ratio).
  - **This seal applies 28 at T-2.** The horizon version (7 at T-2 to T-7) was tested in MILESTONE_1.4.52's pre-registered A/B on
    2026-11-27 and NOT adopted: on the out-of-sample forwards it scored 14/16 at T-2 against 16/16, and better at no horizon. The deployed
    code applies 28 at every rung.
- **Where the call comes from.** Read from this seal's own reasoning chain. The committee read (12 voters weighted by their vote histories)
  was hold at every committee stage: 47.2% from the weighted sum, 40.6% after the momentum beat, 50.5% after the pace step. The press
  consensus for a tighten, at ratio 28, moved it to tighten, 92.3%. The unrouted macro path also called tighten (route: engine stands).
  The press window (2026-10-29 to the cutoff) held 21,643 documents, with 39 of its 41 feed-days fetched. Every priced source refreshed at
  this pass: none stale, none served by a fallback.
- **The server was suspended from 2026-12-07T04:25Z to 2026-12-08T00:07Z** (about 20 hours, all of Monday 12-07 in the US), and nothing
  was acquired in that time. A forecast admits evidence by its PUBLICATION instant, whenever it was acquired, so evidence published in
  that window enters this seal if the bake caught it up before the seal pass read the store (the pass waits for the bake's lock).
  The first pass after the server woke (00:17Z) began freezing outlooks before any bake had run. With the USER's go it was stopped at
  00:46:48Z (no file written), and one bake was run by hand, 00:48:54Z → 01:09:50Z. Its GDELT pass scanned the 85 fifteen-minute files
  listed since the last bake (0 failed; 3 of the newest not yet retrievable), admitting 847 press documents (FOMC 773, ECB 74). Its derive
  read the 785 FOMC documents acquired since 2026-12-07T04:20Z and admitted 4 press-consensus items. That bake STARTED 11 minutes before
  this seal's cutoff. Its GDELT pass (00:49Z) read GDELT's file list through the 00:45Z file: three of the newest listed files were not yet
  retrievable and the 01:00Z file was not yet listed. So press published in about the last hour before the cutoff is NOT in this seal.
  The scheduled 01:07Z bake, which would have read the list about 18 minutes later, was skipped behind the hand bake's lock. This seal's
  pass started at 01:17Z, after that bake.
- Third-party press: the GDELT GKG rolling carrier (deployed 2026-11-10 in 1.4.40; the FOMC/ECB matcher, 1.4.6's control).
- The record pass and the press calibration read FOMC history whose GDELT coverage is NOT uniform: no GKG press for 2021, 2023-03 → 2024-05,
  or 2026-01 → 08 (MILESTONE_1.4.45). The 2022–2024 GDELT corpus (v57) is derived and measured but NOT served.
- Documents are derived hourly by the bake's derive step (1.4.40, from 2026-11-10). The seal reads what was derived before the seal pass
  ran.
- **Duplication is not corroboration, and it is not yet removed.** A speech held under two sources can serve two communication items
  (MILESTONE_1.5.3e). Measured on 2026-12-06/07 for the FOMC: at least 34 served items are a second copy (cross-source, same day; a lower
  bound) and at most 303 of 837 (an upper bound). Event identity, which serves one item per speech, is built (derive v69) and NOT in this
  seal; its A/B will say what it moves.
- **The template defect (MILESTONE_1.5.2, 2026-12-07).** The committed page-template corpus (live since 2026-08-14) strips policy text as
  page furniture from BoE and BoJ documents. No FOMC or ECB template carries decision text (measured), so this FOMC read is not affected
  by that class. The fix is not in this seal.
- Since 2026-11-15 every daily market feed is stamped at its source's FIRST posting (AUDIT H-14; the T-bill closes, for example, post the
  next business day at 16:17 Central). Since 2026-11-20 macro releases are stamped at their publisher's release record (AUDIT H-15). The seal
  records both switches.
- The US policy-rate series lacked 2026-07-30 … 08-25 (never fetched: MILESTONE_1.5.2's census) until 2026-12-06, when the 27 days were
  recovered from FRED. They hold 3.75%, the level on both sides of the gap, so no decision's policy path changed; no board row's cutoff
  lies inside the gap.
- A member's evidence is read only inside the member's term (AUDIT H-26 Part A, fe-cb 2.16.0, deployed 2026-11-23). Title attribution can
  still read a NAMESAKE headline as a member inside a term. That fix (H-26 Part B) is owed by 12-18 and is NOT in this seal. The homonym
  census of 2026-12-06 found no FOMC namesake among the attributed institutional documents (two at the BoE).
- **An attribution defect found on 2026-12-08, before this seal and NOT fixed in it (MILESTONE_1.5.3e).** Every speech captured from the
  New York Fed's site is titled as John C. Williams's, so title attribution reads every one as his. Of the 512 held, 294 carry another
  speaker on their own page. In the year before this seal's cutoff, 24 of the 35 distinct NY Fed speech pages are other officials' (Kartik
  Athreya 7, Anna Nordstrom 4, Roberto Perli 4, and others). Williams, a permanent voter, is read in this forecast from NY Fed speeches
  (neutral in this seal, from 28 signals through 2026-09-29), so other speakers' speeches are among them. How many, and whether the
  call moves, is the fix's A/B to say.
- The FOMC vote record is current through the 2026-10-28 decision. A vote pass is scheduled daily (12:47 Pacific), and an hourly catch-up
  runs it whenever none has completed in the previous 26 hours; either runs only while the server is awake. No FOMC decision was announced
  between 2026-10-28 and this seal's cutoff, so no vote is missing.
- The institutional setting (the US executive's pressure and its appointments) is shown at weight 0 (MILESTONE_1.4.21 / 1.4.48). It
  changes no forecast.
- Code: fe-cb as the table states, recorded in the seal; derive v68. Both are checked against the seal's own config when this note is
  written.
- Everything consumed was knowable at the seal's cutoff. Market prices enter only as regulated or official priced sources.
- Scoring is by direction (ease / hold / tighten) against the announced decision.
