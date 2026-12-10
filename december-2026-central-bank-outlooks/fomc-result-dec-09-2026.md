# Dodona Result: FOMC December 2026 (fomc-2026-12-09)

This note scores the sealed forecasts published in four notes:

- `fomc-t14-nov-26-2026.md`
- `fomc-t7-dec-03-2026.md`
- `fomc-t2-dec-08-2026.md`
- `fomc-t1-dec-09-2026.md`

Those notes are left exactly as published. This is a separate document, so each forecast note keeps its original timestamp.

**Announced 2026-12-09 19:00 UTC: HIKE 25 bp.**
- The target range is now 4%–4¼%, up from 3¾%–4% (held on 2026-10-28).
- The vote was 12–0, with no dissent.
- Interest on reserve balances is 4.15% from 2026-12-10 (the Implementation Note).

**Source:** the FOMC's own statement, `https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209a.htm`, released at
2:00 p.m. EST.
- Fetched with curl at 2026-12-09T23:30:13Z: http 200, 82,814 bytes, sha256
  `6e040b5fae75cc79bb0292757cc47ada1aedcfecb83ea901603416192f797869`.
- The statement's own words: "approved the following statement for release by a 12-0 vote: The Committee decided to raise the target
  range for the federal funds rate by 1/4 percentage point to 4 to 4-1/4 percent".

| Seal | Written (UTC) | Code (fe-cb) | Modal | P(hike-25) | P(tighten) | Direction | Exact outcome |
|---|---|---|---|---|---|---|---|
| T-14 | 2026-11-26 21:53 | 2.16.0 | hike-25 | 57.3% | 91.1% | **correct** | **correct** |
| T-7 | 2026-12-03 01:56 | 2.17.0 | hike-25 | 55.3% | 92.2% | **correct** | **correct** |
| T-2 | 2026-12-08 01:55 | 2.24.2 | hike-25 | 55.5% | 92.3% | **correct** | **correct** |
| **T-1 S (scored)** | 2026-12-09 01:57 | 2.24.5 | **hike-25** | **55.5%** | **92.3%** | **correct** | **correct** |
| T-1 G (comparison) | 2026-12-09 03:36 | 2.24.5 | hike-25 | 55.5% | 92.3% | correct | correct |

**The seals:**
- The SHA-256 of each seal is the one listed in its forecast note.
- Each was re-hashed on 2026-12-09 on the production store and in the repository's custody copies (`campaigns/2026-12/fomc-2026-12-09/`).
- All five hashes match.

## Notes

- **Every seal called the decision exactly.** The modal outcome was hike-25 at all four sealed horizons, and the direction was tighten.
  - The daily outlooks between the seals gave hike-25 every day as well: the ten unsealed rungs T-13 … T-3, excluding T-7, read from
    the production store on 2026-12-09.
- **The exact outcome held a little over half the probability.**
  - hike-25 held 55–57% at every horizon. The rest of the tighten mass sat on hike-50 and hike-75, at 16.9–18.5% each.
  - One decision does not measure calibration.
- **At T-1, the press term made the call, not the committee read.**
  - The T-1 note records, from the seal's own reasoning chain, that the committee read (12 voters weighted by their vote histories) was
    hold at every committee stage: 47.2%, then 40.5%, then 50.5%.
  - The press consensus for a tighten, applied at ratio 28, moved the call to tighten, 92.3%.
  - The Committee then hiked unanimously. The vote-history read, taken alone, would have called this decision wrong. That is recorded
    here as a finding about the committee read. It is not a correction of any published forecast.
- **The press ratio is in-sample.** Ratio 28 comes from 27 of 28 base decisions (MILESTONE_1.4.24), as the T-1 note declares. This
  result is one more out-of-sample decision whose T-1 press window gave a verdict that matched the decision.
- **This decision joins the marquee set.** Under the rolling rule, every rate decision of the four banks from April 2026 on joins the set
  as a forward marquee once its outcome is verified from the bank's own statement. From now until it is absorbed, every board's
  `marquee-pending` line names fomc-2026-12-09. The absorption is a separate, gated change.
