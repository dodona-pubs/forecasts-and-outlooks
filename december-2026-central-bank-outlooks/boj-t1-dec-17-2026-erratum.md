# Dodona Forecast: BoJ December 2026, T-1 (boj-2026-12-18): erratum, the engine's unrouted call

**Decision:** 2026-12-18, Policy Board statement (no fixed release time; usually around 03:00 UTC).
**This erratum does not change the forecast.** The T-1 seal (SHA-256 `dbdc6915e72acca2f1af0867b18189361c0ee13231a11f9ad5faca6f801f3ed0`)
is write-once, and its note (`boj-t1-dec-17-2026.md`, SHA-256 `59f19e2468c93a2b4ab7ea57abcc9fa2bdc7d524413ceff6e0006f5e7ff506b6`) is never edited. This file
corrects one sentence of that note. It was written 2026-12-17 11:55 UTC, after the note and before the decision.

---

## The error (ours)

- **The note says** the engine "makes no call of its own (the seal records its shadow, unrouted, call as none; the T-2 note said its
  unrouted call was hold, which the T-2 seal does not record: corrected here)".
- **That is wrong, and the T-2 note was right.** The engine's three directions are ease, none and tighten, and "none" is the HOLD
  direction (a move of sign 0), not a missing call. The T-7, T-2 and T-1 seals all record the engine's modal direction and its
  unrouted (shadow) call as `:none`, that is, hold.
- **Read correctly, the call is as the T-2 note put it:** the engine is unsure (its margin 23.5%, 47/200, under the course route's
  bar of 35%) and its unrouted call is hold; the Policy Board's own revealed course disagrees by a margin of 1, over the bar of 15%; so
  the course route decides, **hike-25, 59.4%**. Nothing else in the note changes.
- **Why it happened:** the reasoning chain prints the direction's internal name ("the shadow (unrouted) call was none"). The same
  misreading was caught once before, on 2026-12-12 (the BoE's "modal none"), and judged cosmetic then. It has now put a false sentence
  in a note, so printing the outcome beside the direction ("none (hold)") is owed: registered before code, with batch 7 (2026-12-22..23).
