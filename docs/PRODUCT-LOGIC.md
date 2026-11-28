# Product Logic — PoraShikhi / Bornomala

**Last updated**: 2026-09-05
**Authority**: Bappy's explicit product clarification on 2026-09-05. This supersedes earlier broad-literacy, writing-course, alphabet-completion, and account-first proposals.
**Project slug**: bornomala. App name: PoraShikhi.

## The outcome

Help a learner read a small, specific piece of Bangla text they need in daily life as quickly as useful supervised practice allows. Success is reading that chosen material; it is not finishing the alphabet or learning to write.

Example: a supervisor wants a learner to read শনিবার, রবিবার, সোমবার and a short schedule such as সোমবার ৩ দিন. The supervisor enters relevant text quickly, reviews its component cards, and practises only those letters, vowel marks, words, and numbers with the learner. The original text remains the goal and the final reading check.

## People and evidence

- Primarily adults, including older adults with little reading experience; young people can also use this supervised tool.
- A teacher, family member, or other helper operates the controls and judges spoken reading. The learner reads or identifies the visible item aloud.
- Independent self-assessment and automated speech grading are not required. Use dignified, simple Bangla labels; no age gates or separate child course.
- Bappy reports that the first pilot with an older person showed improvement. This is qualitative owner-reported evidence, with no measured accuracy curve or proof of general efficacy. Preserve the May teaching journal as historical observation.

## Standing requirements

1. **Fully usable without login.** Creating/editing paths, practising, breaks, reading checks, and saving on this device all work anonymously. Accounts/cloud sync are outside this programme.
2. **Targeted content.** Teach items needed for the supplied text. Built-in alphabet/number paths remain optional, never prerequisites. One- and two-card paths are valid.
3. **Quick setup.** Enter or paste short text, review generated items, then practise immediately. Saving/reusing and editing a custom path stay simple.
4. **Assisted reading.** The supervisor teaches unfamiliar items and marks responses; the app structures repetition. No writing lessons, handwriting recognition, or tracing programme. A future writing aid is considered only if it clearly serves reading and Bappy explicitly requests it.
5. **Short sessions with humane breaks.** Recommend a break; the supervisor can pause, resume, end, or deliberately continue based on the learner's condition. A cap never imposes a same-day lockout.
6. **Correct sessions.** Count active practice time, not app age or time in menus/background. Scope attempts and breaks to the current session. New sessions do not inherit exhausted counters.
7. **No accidental or endless drilling.** Display, queue, grade, and saved progress agree. Struggling cards need teaching and another opportunity, not starvation or an endless loop. Repetition in a one-card path is expected and has clear transitions and break controls.
8. **Honest progress.** Practice completed differs from reading independently. Card graduation is a scheduling signal; a supervisor's reading check establishes whether the supplied target was read.
9. **PWA.** Installable, mobile-friendly, offline after initial caching, with local persistence and safe updates. Android Chrome and iPhone Safari/home-screen behaviour must be checked and reported separately.
10. **Preserve the infrastructure.** Improve the existing Expo/React Native web app; no framework rewrite, broad redesign, or full-alphabet course.

## Planned target-text flow — not yet implemented

1. Supervisor enters the original words/sentence/numbers.
2. App preserves that text and derives reviewable word/number cards plus Bangla component cards.
3. Supervisor keeps/removes/reorders components and chooses the immediate focus.
4. Learner practises; supervisor grades, teaches again, or pauses.
5. App suggests breaks with a clear supervisor override.
6. Supervisor can show the original target at any time and record independent reading, help needed, or revisit.
7. A later session can recheck the same target without blocking today's success or forcing next-day attendance.

Bangla decomposition must preserve logical reading units. Do not split UTF-16 code units or treat every Unicode code point as an independently readable letter. Vowel marks need contextual rendering; virama/joiners need cluster handling; conjuncts must remain recognisable. Keep original target text separately from normalized comparison keys. Automatic breakdown is a reviewed aid, not a claim of perfect linguistic analysis.

## Current versus planned

At v1.15.1: Expo SDK 54, React Native 0.81, TypeScript, React Native Web; AsyncStorage holds local progress and custom presets. Built-in cards, manually composed custom word paths, grading, path editing, and celebrations exist.

Not yet shipped: safe sentence decomposition, a target-reading check, corrected breaks, reliable offline PWA packaging, and remaining stabilization prompts. parseWordInput currently only splits commas. FIX-01's three-card starting set is shipped; other loop causes remain.

See [PROMPT-INDEX.md](PROMPT-INDEX.md) for ranking and [the implementation sequence](plans/bornomala-targeted-reading-implementation-sequence.md) for dependency order. Pending means authored, not implemented.

## Acceptance standard

- Useful practice starts without an account or unrelated content completion.
- Every accepted grade applies once to the chosen path's displayed item.
- Errors, tiny paths, targeted picks, reloads, and edits do not cause unintended stuck loops.
- Supervisor breaks and overrides preserve progress.
- The original target can be read and checked directly, with no writing task.
- A tested installed build reopens offline after caching and saves progress.
- Simulations assess scheduling/state correctness. Supervised observations assess actual reading of the target. Never turn simulated accuracy into promised learning time.

## Deferred

Required accounts, cloud sync, multi-learner account management, autonomous teaching, automatic speech grading, complete-alphabet curriculum, generic courses, writing lessons, social features, monetization, and unsolicited redesign. Optional reviewed audio can be revisited later; receiving instruction must not automatically count as failure.
