# Dodona Result: BoE December 2026 (boe-2026-12-17)

This note scores the sealed forecasts published in four notes:

- `boe-t14-dec-03-2026.md`
- `boe-t7-dec-10-2026.md`
- `boe-t2-dec-15-2026.md` (with its addendum, `boe-t2-dec-15-2026-press-addendum.md`, which changed no forecast)
- `boe-t1-dec-16-2026.md`

Those notes are left exactly as published. This is a separate document, so each forecast note keeps its original timestamp.

**Announced 2026-12-17 12:00 UTC: HOLD.**
- Bank Rate stays at 4%, where the Committee raised it on 2026-11-05.
- The vote was 5–4. Andrew Bailey, Sarah Breeden, Swati Dhingra, Dave Ramsden and Alan Taylor voted to hold. Megan Greene, Clare
  Lombardelli, Catherine L Mann and Huw Pill voted to raise Bank Rate by 0.25 percentage points, to 4.25%.

**Source:** the Bank's own Monetary Policy Summary and minutes,
`https://www.bankofengland.co.uk/monetary-policy-summary-and-minutes/2026/december-2026`, "Published on 17 December 2026".
- Fetched with curl at 2026-12-17T12:02:30Z: http 200, 111,071 bytes, sha256
  `9e55f674dae50694012ebfac762f1031c8d0fc999c3086df2a1d96c34b2be3fc`. The page is the release, not the pre-release placeholder the
  same URL served before 12:00 (it carries no "to be published").
- The Summary's own words: "At its meeting ending on 16 December 2026, the Monetary Policy Committee (MPC) voted by a majority of 5-4
  to maintain Bank Rate at 4%. Four members voted to increase Bank Rate by 0.25 percentage points, to 4.25%."

| Seal | Written (UTC) | Code (fe-cb) | Modal | P(hold) | P(hold direction) | Direction | Exact outcome |
|---|---|---|---|---|---|---|---|
| T-14 | 2026-12-04 02:18 | 2.17.0 | hold | 66.5% | 66.5% | **correct** | **correct** |
| T-7 | 2026-12-10 20:49 | 2.24.10 | hold | 66.6% | 66.6% | **correct** | **correct** |
| T-2 | 2026-12-15 20:53 | 2.25.3 | hold | 66.7% | 66.7% | **correct** | **correct** |
| T-1 S (scored) | 2026-12-17 02:07 | 2.25.7 | hold | 66.7% | 66.7% | **correct** | **correct** |
| T-1 G (comparison) | — | — | MISSED | — | — | — | — |

**The seals:**
- The SHA-256 of each seal is the one listed in its forecast note.
- Each was re-hashed on 2026-12-17 on the production store and in the repository's custody copies (`campaigns/2026-12/boe-2026-12-17/`).
- All four hashes match, and so does the T-1 G arm's MISSED marker
  (`70f34b369e9a365fb3db43f1450db9d45d3620ef051dd10e91f5bf58ca9e1e97`). The G arm was recorded MISSED at its due pass (ROADMAP_2026-11
  C1), so this decision has no comparison seal.

## Notes

- **Every seal called the decision exactly.** The modal outcome was hold at all four sealed horizons, at 66.5–66.7%.
- **The rest of the distribution leaned the wrong way.** Every seal put more probability on a cut than on a hike: ease 18.8% against
  tighten 14.5–14.7%. The Committee split 5–4, and all four dissents were for a hike. One decision does not measure calibration, but the
  direction of the minority mass is recorded here as a finding.
- **The member reads and the votes.** The T-1 seal's member reads (its reasoning chain) against the recorded votes:
  - Of the four who voted to raise, the seal read one as hawk (Mann, from her own signals to 2026-11-05). It read Greene and
    Lombardelli as neutral from their own signals, and Pill as neutral because his newest signal (2026-09-03) was past the 91-day
    staleness bound (his undecayed consensus was hawk).
  - Of the five who voted to hold, the seal read four as neutral (Bailey and Dhingra carried forward past the staleness bound; Breeden
    and Ramsden from their own signals) and one as hawk (Taylor, from his own signals to 2026-09-29).
  - A member's read is a stance, not a predicted vote, so this is a finding about the member read. It is not a correction of any
    published forecast.
- **The call was the engine's own, and the press made no contribution.** At T-1 the engine was confident (margin 47.9%, over the
  course route's bar of 35%), so its call stood. The press window held 93 documents (30 naming the Bank) and read no verdict. The
  standing reader read one story, and a window that sparse needs two (the T-1 note leads with this). A right call does not show that
  the defects the notes led with did not matter. The BoE's press was uncaptured for most of this cycle, and the T-2 addendum says so.
- **This decision joins the marquee set.** Under the rolling rule, every rate decision of the four banks from April 2026 on joins the set
  as a forward marquee once its outcome is verified from the bank's own statement. From now until it is absorbed, every board's
  `marquee-pending` line names boe-2026-12-17. The absorption is a separate, gated change.
