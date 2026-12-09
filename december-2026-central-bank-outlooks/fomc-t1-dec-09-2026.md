# Dodona Forecast: FOMC December 2026, T-1 (fomc-2026-12-09)

**Decision:** 2026-12-09, FOMC statement at 19:00 UTC.
**A sealed forecast, write-once, scored after the announcement and never revised.** This note renders ONE seal made before the
announcement. The artifact (the full exact-rational distribution, the reasoning chain, and the store and config identity) stays on
the production store. The SHA-256 below commits to its bytes. This file is never edited: each later seal and the result are
published as separate files.

---

## Seals

| Horizon | Evidence cutoff (UTC) | Written (UTC) | Code (fe-cb) | Modal | Ease | Hold | Tighten |
|---|---|---|---|---|---|---|---|
| T-1 | 2026-12-09 01:00 | 2026-12-09 01:57 | 2.24.5 | **hike-25** | 2.1% | 5.5% | 92.3% |

## Full distribution (T-1)

| Outcome | T-1 |
|---|---|
| cut-75 | 0.6% |
| cut-50 | 0.6% |
| cut-25 | 0.9% |
| hold | 5.5% |
| hike-25 | **55.5%** |
| hike-50 | 18.4% |
| hike-75 | 18.4% |

**Priced legs:** every leg refreshed at this seal.

## Artifacts (SHA-256 of the sealed file)

| Seal | Path on the production store | SHA-256 | Bytes |
|---|---|---|---|
| T-1 | `results/probation-145/fomc-2026-12-09.S.ddn` | `5c6c9e0f5ee3876f761e9b9098e584bf04b3c9864275f238bacd8114e0e43bad` | 165,588 |

## Notes (declared)

- The press read is the STANDING reader. The press-reading rule (MILESTONE_1.4.44) is not adopted before the December seals: its known
  misreadings (a)–(d) and the anticipation-phrasing coverage gap apply.
- **Horizon.** This is a T-1 forecast, the horizon every deploy is gated on. This seal is made by fe-cb 2.24.5 (thornhill 1.52.1),
  deployed 2026-12-08T23:25:55Z, derive v69. Three releases reached the server on 2026-12-08: 2.24.3 (03:25:01Z), 2.24.4 (03:28:04Z)
  and 2.24.5 (23:25:55Z). Each was gated on the T-1 board against the code it replaced, at a pin: 0 of 156 rows differed by full text
  (2.24.3 at 2026-12-08T02:04:09Z, 2.24.4 at 02:41:04Z, 2.24.5 at 22:04:31Z). Each board read base 125/140 and base-marquee 7/9;
  forward 16/16; marquees 23/25 (missed: boj-2024-03-19 and fomc-2024-09-18); 141/156 beside. Every gated board since 2.16.0 has read
  the same split with the same misses.
  - **2.24.3** changes when a seal is made, not what it reads. A seal pass judges each rung against the last COMPLETED bake: a rung is
    sealed from a bake that STARTED at or after its evidence cutoff, or, at its last chance (its window closing within the hour), from
    the newest completed bake. The seal records that bake.
  - **2.24.4** changes the derive of NEW Bank of England and Bank of Japan documents (below, the template defect). No FOMC or ECB
    document's read changes: no refused template belongs to their sources or hosts.
  - **2.24.5** changes which corpus version one declared exclusion (a 2023 ECB item) is paired with. It is inert unless that corpus is
    served, and it is not, so this forecast reads exactly what 2.24.4 would.
- **The press term at T-1.** A press verdict multiplies the odds of its direction by 28 (MILESTONE_1.4.24: of the 28 base decisions whose
  T-1 press window gave a verdict, 27 matched the decision's direction; in-sample).
  - By bank (MILESTONE_1.4.51's table, run on 2026-11-25): the FOMC gave 10 verdicts at T-1, of which 9 matched; the ECB 8, the BoE 6
    and the BoJ 4, all matched.
  - Out of sample: 14 of the 16 forward decisions' T-1 windows gave a verdict, and all 14 matched (reported, never used in a ratio).
- **Where the call comes from.** Read from this seal's own reasoning chain. The committee read (12 voters weighted by their vote histories)
  was hold at every committee stage: 47.2% from the weighted sum, 40.5% after the momentum beat, 50.5% after the pace step. The press
  consensus for a tighten, at ratio 28, moved it to tighten, 92.3% (margin 86.8%). The unrouted macro path agrees (route: engine
  stands). The press window (2026-10-29 to the cutoff) held 22,511 documents, with 40 of its 42 feed-days fetched (the GDELT GKG route:
  21,315 admitted, recall 91.5%). Every priced source refreshed at this pass: none stale, none served by a fallback. This is the T-1
  pair's S seal (the scored forecast of record). The pair's comparison seal G (the same forecast with the press consensus read
  from the story graphs, MILESTONE_1.4.5; not scored) sealed at 03:36:17Z with exactly the same distribution, to the rational: hike-25,
  tighten 92.3% (`results/probation-145/fomc-2026-12-09.G.ddn`, sha256 cdd48d96bf06984ba214d868f36be896234183482022c522226cb750567b80f7,
  165,631 bytes). It took 5,940 s, during which the server's 02:07Z and 03:07Z bakes were skipped behind the pass; neither affects these
  seals, whose evidence closed at the cutoff.
- **The server was suspended from about 2026-12-08T04:35Z to about 21:28Z** (about 17 hours: the last write seen before it was at
  04:34Z, and the scheduled 05:05Z job never started; the 21:07Z bake did not run, and the server answered at 21:29:05Z). Nothing was
  acquired in that time. A forecast admits evidence by its PUBLICATION instant, whenever it was acquired, so evidence published in that
  window enters this seal if a bake caught it up before the seal pass read the store. Since fe-cb 2.24.3 a seal pass waits for a bake that STARTED
  at or after the seal's cutoff, and the seal records it: this seal's bake started 2026-12-09T01:07:01Z, seven minutes after the cutoff,
  and completed at 01:20:10Z (verdict ready). The seal pass began at 01:22:17Z. That bake's GDELT pass (01:07:27Z) read GDELT's file
  list through the 01:00Z file (five files, none failed or unretrievable; 37 FOMC press documents admitted), so press that GDELT had
  processed by the cutoff is in this seal. The bakes since the wake (22:07Z and 00:07Z; the 23:07Z bake was skipped behind the evening
  outlook pass) caught the 17 suspended hours up.
- Third-party press: the GDELT GKG rolling carrier (deployed 2026-11-10 in 1.4.40; the FOMC/ECB matcher, 1.4.6's control).
- The record pass and the press calibration read FOMC history whose GDELT coverage is NOT uniform: no GKG press for 2021, 2023-03 → 2024-05,
  or 2026-01 → 08 (MILESTONE_1.4.45). The 2022–2024 GDELT corpus (v57) is derived and measured but NOT served.
- Documents are derived hourly by the bake's derive step (1.4.40, from 2026-11-10). The seal reads what was derived before the seal pass
  ran.
- **Duplication is not corroboration, and it is not yet removed.** A speech held under two sources can serve two communication items
  (MILESTONE_1.5.3e). Measured on 2026-12-06/07 for the FOMC: at least 34 served items are a second copy (cross-source, same day; a lower
  bound) and at most 303 of 837 (an upper bound). Event identity, which serves one item per speech, is built (MILESTONE_1.5.3e, not
  released) and NOT in this seal; its A/B will say what it moves.
- **The template defect (MILESTONE_1.5.2, 2026-12-07).** The committed page-template corpus (live since 2026-08-14) strips policy text as
  page furniture from BoE and BoJ documents. Since fe-cb 2.24.4 (derive v69) the derive keeps the 25 templates measured as BoE and BoJ
  policy text in newly derived documents. The stored history of the two affected sources (corpus 70: the BoE Monetary Policy Summaries
  and the BoJ statements, re-derived) was measured on 2026-12-08 against the store: every item it re-derived equals the one it
  replaces apart from its version stamp, and on a pinned A/B it moved no board row. It is NOT served at this seal. The general fix (the template learner refusing document text) was measured on an unseen build on 2026-12-08 and withdrawn: it kept every document passage but also refused one recurring legal notice, past its registered limit. A successor is being designed; nothing of it is in this seal.
  No FOMC or ECB template carries decision text (measured), so this FOMC read is not affected by that class.
- Since 2026-11-15 every daily market feed is stamped at its source's FIRST posting (AUDIT H-14; the T-bill closes, for example, post the
  next business day at 16:17 Central). Since 2026-11-20 macro releases are stamped at their publisher's release record (AUDIT H-15). The seal
  records both switches.
- The US policy-rate series lacked 2026-07-30 … 08-25 (never fetched: MILESTONE_1.5.2's census) until 2026-12-06, when the 27 days were
  recovered from FRED. They hold 3.75%, the level on both sides of the gap, so no decision's policy path changed; no board row's cutoff
  lies inside the gap.
- A member's evidence is read only inside the member's term (AUDIT H-26 Part A, fe-cb 2.16.0, deployed 2026-11-23). Title attribution can
  still read a NAMESAKE headline as a member inside a term. That fix (H-26 Part B) is owed by 12-18 and is NOT in this seal. The homonym
  census of 2026-12-06 found no FOMC namesake among the attributed institutional documents (two at the BoE).
- **The New York Fed attribution defect (found 2026-12-08, MILESTONE_1.5.3e) is NOT fixed in this seal.** Every speech captured from the
  New York Fed's site is titled as John C. Williams's, so title attribution reads every one as his. Of the 512 held, 294 carry another
  speaker on their own page. In the year before the T-2 seal's cutoff, 24 of the 35 distinct NY Fed speech pages are other officials'
  (Kartik Athreya 7, Anna Nordstrom 4, Roberto Perli 4, and others). Williams, a permanent voter, is read in this forecast from NY Fed
  speeches, so other speakers' speeches are among them: in this seal he reads neutral, from 28 signals through
  2026-09-29, the most recent an NY Fed speech capture. The fix (each page's stated speaker) is built and NOT released; how
  many of his signals move, and whether the call moves, is its A/B to say.
- The FOMC vote record is current through the 2026-10-28 decision. A vote pass is scheduled daily (12:47 Pacific), and an hourly catch-up
  runs it whenever none has completed in the previous 26 hours; either runs only while the server is awake. No FOMC decision was announced
  between 2026-10-28 and this seal's cutoff, so no vote is missing.
- The institutional setting (the US executive's pressure and its appointments) is shown at weight 0 (MILESTONE_1.4.21 / 1.4.48). It
  changes no forecast.
- Code: fe-cb as the table states, recorded in the seal; derive v69. Both are checked against the seal's own config when this note is
  written.
- Everything consumed was knowable at the seal's cutoff. Market prices enter only as regulated or official priced sources.
- Scoring is by direction (ease / hold / tighten) against the announced decision.
