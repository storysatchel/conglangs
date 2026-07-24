---
title: "Kisangani/Expanse worldbuilding cross-check: KFN/SRS prefix collisions, sika/Sika naming pun"
category: skills
tags:
  - topic/worldbuilding
  - topic/conlang
  - project/kisangani
summary: "The Expanse worldbuilding doc assigns duplicate ship-registry prefixes (KFN, SRS) to unrelated nations; one collision (KFN) is already load-bearing in kisangani diegetic samples."
tier: supporting
related: []
extends: null
contradicts: null
superseded_by: null
capture_source: claude-session
project: "SLOG (Kisangani conlang wiki)"
base_confidence: 0.75
lifecycle: draft
lifecycle_changed: 2026-07-23
provenance:
  extracted: 0.9
  inferred: 0.1
sources:
  - "SLOG session (2026-07-23)"
---

# Kisangani/Expanse worldbuilding cross-check

Findings from running `/story-consistency-monitor` over `src/kisangani/diagetic_samples/mbizi_enforcement.md.au`
against `~/Downloads/Worldbuilding and Homebrewing for The Expanse RPG (WIP).md`, the reference
setting doc for the Kisangani conlang project.

## Ship-registry Prefix collisions in the worldbuilding doc

**Problem:** The worldbuilding doc's per-nation stat blocks (`**Prefix:** XXX`) assign the same
prefix code to two different, unrelated nations in two places:
- `KFN` → both *Free Territory of Kubileya* (Sigma Draconis, anarcho-syndicalist) and
  *Federated States of Kisangani* (Altair, the decolonial Great Power the whole `src/kisangani/`
  conlang project is about).
- `SRS` → both *Republic of Salusa* (Sirius) and *Republic of Scipio* (Epsilon Indi).

**Root cause:** Straightforward drafting oversight in a WIP doc — prefixes elsewhere in the doc
are unique 3-4 letter acronyms derived from each nation's name/system, and these two just happen
to collide (Kubileya/Kisangani both plausibly abbreviate to "K.F.N."-shaped codes; Salusa/Scipio
both start with S).

**Confirmed by:** `grep -n "Prefix:"` over the full doc — 18 prefix lines, exactly two exact-string
duplicates (`KFN` x2, `SRS` x2), all others unique.

**Notes:** The `KFN` collision is not just a reference-doc typo — it's already live in project
content: `src/kisangani/diagetic_samples/altair_trade_protocols.md.au` uses `(KFN??)` as
Kisangani's own jurisdiction code for ship lockdown enforcement ("Zvombo uzororo mamlaka KFN").
If the doc is ever corrected, that `.au` file (and the compiled `.md`/audio built from it) needs
the prefix updated too. `^[inferred]` recommendation: resolve which nation keeps `KFN` before it
propagates into more samples.

## `sika` (creation_epoch) doubles as the name of Kisangani's moon — confirmed intentional

**Behavior:** `lexicon.csv` maps the English gloss `creation_epoch` → conlang word `sika`. The
worldbuilding doc separately gives Kisangani exactly one moon, named **Sika**. Multiple diegetic
samples (`altair_trade_protocols.md.au`, `treaty_sika.md.au`, `naval_charter.md.au`,
`mbizi_enforcement.md.au`) all use phrases like "station#LOC16 creation_epoch" / "space of
creation_epoch" — i.e. "station/space at Sika."

**Explanation:** This reads as deliberate in-universe wordplay (the moon named for the concept of
"creation epoch" in the conlang) rather than a naming collision to flag as an error, since it's
used consistently across every sample that references it.

**Confirmed by:** Cross-referenced `lexicon.csv`, the worldbuilding doc's Kisangani stat block, and
four separate `.au` sample files — all consistent, no contradicting usage found.

**Notes:** Worth remembering so a future consistency pass doesn't misflag "sika" appearing as both
a common noun (creation_epoch) and a proper noun (the moon Sika) as an error — it's intentional.
Separately, the `(word??)` fallback marker (e.g. `(kisangani??)`, `(altair??)`, `(KFN??)`) is a
pervasive, pre-existing convention across nearly every `.au` sample for lexicon-missing terms —
not a new or file-specific bug, just an existing coverage gap in `lexicon.csv` for proper nouns.
