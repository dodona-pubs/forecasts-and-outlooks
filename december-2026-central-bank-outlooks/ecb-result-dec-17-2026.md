# Dodona Result: ECB December 2026 (ecb-2026-12-17)

This note scores the sealed forecasts published in four notes:

- `ecb-t14-dec-03-2026.md`
- `ecb-t7-dec-10-2026.md`
- `ecb-t2-dec-15-2026.md`
- `ecb-t1-dec-16-2026.md`

Those notes are left exactly as published. This is a separate document, so each forecast note keeps its original timestamp.

**Announced 2026-12-17 13:15 UTC: HIKE 25 bp.**
- The deposit facility rate is now 2.75%, the main refinancing rate 2.90% and the marginal lending rate 3.15%, with effect from
  2026-12-23. Each rose by 25 basis points.

**Source:** the ECB's own press release, "Monetary policy decisions", 17 December 2026,
`https://www.ecb.europa.eu/press/pr/date/2026/html/ecb.mp261217~97b834c192.en.html` (found in the ECB's press RSS feed at 13:16:32Z,
dated 14:15 CET).
- Fetched with curl at 2026-12-17T13:16:38Z: http 200, 107,707 bytes, sha256
  `60ce45c0bad367d014c46347eb36040c9b2d995b4450f3e80e6740086fbb3e73`.
- The release's own words: "The Governing Council today decided to raise the three key ECB interest rates by 25 basis points. [...]
  Accordingly, the interest rates on the deposit facility, the main refinancing operations and the marginal lending facility will be
  increased to 2.75%, 2.90% and 3.15% respectively, with effect from 23 December 2026."

| Seal | Written (UTC) | Code (fe-cb) | Modal | P(hike-25) | P(tighten) | Direction | Exact outcome |
|---|---|---|---|---|---|---|---|
| T-14 | 2026-12-04 02:11 | 2.17.0 | hike-25 | 93.3% | 98.9% | **correct** | **correct** |
| T-7 | 2026-12-10 19:59 | 2.24.10 | hike-25 | 91.1% | 95.9% | **correct** | **correct** |
| T-2 | 2026-12-15 20:04 | 2.25.3 | hike-25 | 91.8% | 96.2% | **correct** | **correct** |
| T-1 S (scored) | 2026-12-17 01:50 | 2.25.7 | hike-25 | 91.9% | 96.3% | **correct** | **correct** |
| T-1 G (comparison) | — | — | MISSED | — | — | — | — |

**The seals:**
- The SHA-256 of each seal is the one listed in its forecast note.
- Each was re-hashed on 2026-12-17 on the production store and in the repository's custody copies (`campaigns/2026-12/ecb-2026-12-17/`).
- All four hashes match, and so does the T-1 G arm's MISSED marker
  (`7c5c4085bcca0ab597c58151c778ed75cf50f04e343d257743cb17e4bc96201c`). The G arm was recorded MISSED at its due pass (ROADMAP_2026-11
  C1), so this decision has no comparison seal.

## Notes

- **Every seal called the decision exactly.** The modal outcome was hike-25 at all four sealed horizons, at 91.1–93.3%, and the
  direction was tighten (95.9–98.9%).
- **At three of the four horizons, the press term made the call.** Each seal's own reasoning chain:
  - The committee read (21 voters, weighted) gave hike-25 at every horizon: 73.6% at T-14, 56.0% at T-7, 58.1% at T-2, 58.4% at T-1.
  - At T-14 the pace stage kept hike-25 (71.8%: 85 days since the last move, inside the 90-day pace window).
  - At T-7, T-2 and T-1 the pace stage read a "concluded-terminal beat" (one leading hold, a demonstrated pause) and boosted the
    no-move mass, so the modal became **hold**: 51.8%, 49.9% and 49.6%.
  - The press consensus for a tighten, applied at ratio 28, then moved each of those three to hike-25.
  - The Governing Council hiked. Taken alone, the pace stage's pause reading would have called this decision wrong at three horizons.
    That is recorded here as a finding about the pace stage. It is not a correction of any published forecast.
- **The press term rests on one carrier.** As the T-1 note leads with, the GDELT GKG rolling carrier was the only third-party press
  route read for the ECB in this cycle. The press ratio is in-sample: ratio 28 comes from 27 of 28 base decisions (MILESTONE_1.4.24).
  This result is one more out-of-sample decision whose T-1 press window gave a verdict that matched the decision.
- **This decision joins the marquee set.** Under the rolling rule, every rate decision of the four banks from April 2026 on joins the set
  as a forward marquee once its outcome is verified from the bank's own statement. From now until it is absorbed, every board's
  `marquee-pending` line names ecb-2026-12-17. The absorption is a separate, gated change.
