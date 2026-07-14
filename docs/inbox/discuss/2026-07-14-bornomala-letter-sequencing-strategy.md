# Letter Sequencing Strategy — What Order Should Letters Be Taught In?

**Created**: 2026-07-14 (from the full project audit, `docs/AUDIT-2026-07.md`)
**Type**: Discuss — curriculum design exploration, needs research + Bappy's teaching experience
**Owner**: Bappy (with an AI research pass)
**Status**: Open

---

## The observation

Bappy flagged "how we show people the next letter in the sequence" as a likely issue. The audit found the *within-session* sequencing bugs (variety loop → FIX-01), but the *across-letters* order is a separate, unexamined layer: presets feed letters strictly in dataset order — the traditional alphabet order (স্বরবর্ণ অ→ঔ, then ব্যঞ্জনবর্ণ ক→হ).

Traditional order is NOT optimal for reading acquisition:

- **Frequency-first** teaches high-utility letters sooner — a learner who knows the 15 most frequent letters can start decoding real words weeks earlier (the app's stated goal: "practical reading fast").
- **Confusable separation**: visually similar pairs (ব/র/ক, ঘ/য, চ/ছ, ড/ভ, ূ/ু…) taught back-to-back produce persistent confusion; spacing them apart is standard practice.
- **Word-building order**: sequence letters so that after every few letters, a real word becomes spellable (অ+ম+া → আম…) — powers the reward loop with "I read a word!" moments, far stronger than confetti.

## Questions to explore

1. Is there a published Bangla letter-frequency ranking for common adult-reader text? (Research pass.)
2. Which letter pairs did real learners actually confuse in Bappy's teaching sessions? (The 2026-05-04 session journal + future telemetry.)
3. Should preset groups stay "alphabet chapters" (familiar to teachers) with only the *within-preset* order optimized — or should a parallel "fast reading path" preset series encode the optimized order?

## Next action

One research-pass prompt (frequency data + a proposed order with confusable spacing), then a teaching-session validation. Do after FIX-01/02 land — sequencing tuning on a broken loop measures nothing.
