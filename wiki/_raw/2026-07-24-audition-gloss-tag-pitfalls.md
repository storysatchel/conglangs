---
title: "Audition Compiler Gloss/Tag Pitfalls (Kisangani)"
category: skills
tags:
  - topic/audition-compiler
  - kisangani
  - conlang-tooling
  - troubleshooting
summary: "Two silent-failure patterns in the Audition build for Kisangani Basic: double class-prefixing when a lexicon root already bakes in its prefix, and bare CL16/17/18 tags on prepositions having no morphology rule."
tier: supporting
related: []
extends: null
contradicts: null
superseded_by: null
capture_source: claude-session
project: "SLOG / kisangani conlang"
base_confidence: 0.85
lifecycle: draft
lifecycle_changed: 2026-07-24
provenance:
  extracted: 0.9
  inferred: 0.1
sources:
  - "SLOG session (2026-07-24)"
---

# Audition Compiler Gloss/Tag Pitfalls (Kisangani)

Found while filling ~60 missing lexicon roots for `src/kisangani/Gov_and_Legal/kisangani_trade_agreement.md.au`. Both issues are silent — the compiler doesn't error, it just produces a wrong-looking output word — so they're easy to miss without eyeballing the compiled `.md`.

## Double class-prefixing when a root already bakes in its own prefix

**Problem:** Adding `section,chikamu` to `lexicon.csv` and using `section#CL7` in a `.md.au` source produced `Chichikamu` instead of `Chikamu`.

**Root cause:** `chikamu` is real Shona for "section/portion," already carrying its class-7 `chi-` prefix. `morphology.yaml`'s `CL7` rule unconditionally prepends `chi` to whatever the lexicon stores (`^ -> chi`, no existing-prefix guard). So any lexicon root that is itself already a "frozen" class-prefixed word double-prefixes when tagged with that same class in the gloss text. Confirmed the same failure mode with `council,dare` under `#CL5` (`dare` is real Shona's already-class-5-frozen form; naive `CL5` rule produced `ridare`).

**Fix:** Store the *bare* root (prefix stripped) in `lexicon.csv` and let the class tag reconstruct the canonical prefixed form:
- `section,chikamu` → `section,kamu` (CL7 prepends `chi` → `chikamu`, correct)
- For `dare` specifically (can't strip further — `d` is the radical), added a one-line self-identity exception to `morphology.yaml`'s `CL5` list, mirroring the pre-existing `^ganda$ -> ganda` exception:
  ```yaml
  CL5:
  - - ^ganda$
    - ganda
  - - ^dare$
    - dare
  - - ^
    - ri
  ```
- Same pattern was already used for `charter`/`document`: stored as bare `zivo` (not `chizivo`) so `#CL7` reconstructs `chizivo` correctly — this worked first try because I'd stored it bare from the start.

**Confirmed by:** recompiled with `bun tools/audition/au -s -C src/kisangani`; output changed from `Chichikamu`/`ridare` to correct `Chikamu`/`dare`; `make build` passed clean across all languages afterward.

**Notes:** `AGENTS.md` for this language already documents this exact class of bug for CL7/CL8/CL11 ("prevent double-prefixing by detecting existing initial prefixes"), but the guard only exists for CL8's chi/ki-detection regex — CL5 and CL7 still unconditionally prepend. Worth generalizing later: a real fix would make morphology.yaml detect an already-present class prefix generically instead of requiring a per-word exception line.

## Bare `#CL16`/`#CL17`/`#CL18` tags on prepositions have no morphology rule

**Problem:** `between#CL18`, `into#CL18`, `upon#CL16`, `from#CL17`, `by#CL16`, `to#CL17` all compiled to literal unresolved `(word??)#CLxx??` markup, even when the base word (e.g. `to,ku`) existed in `lexicon.csv`.

**Root cause:** `morphology.yaml` only defines **`LOC16`/`LOC17`/`LOC18`** (locative-class prefix rules: `pa-`/`ku-`/`mu-`). There is no bare `CL16`/`CL17`/`CL18` rule at all, so those tags are simply unrecognized — both the word segment and the tag segment fail. This exact broken pattern (`(ku#CL17??)`) already exists, unfixed, in at least two other files in the corpus: `Gov_and_Legal/solar_confederation_transit_form.md.au` and `Gov_and_Legal/salusa_customs_quarantine.md.au`.

**Workaround / Pattern:** The convention that actually works elsewhere in this corpus is to leave locative/instrumental prepositions **untagged** — e.g. `with,na` is used bare as `with` (no `#CL*` suffix) and resolves cleanly. Stripped the erroneous `#CL16/17/18` suffixes from all six prepositions in `kisangani_trade_agreement.md.au` and added plain (untagged) lexicon entries (`between,pakati` / `into,mukati` / `upon,pamusoro` / `from,kubva` / `by,na`) instead of trying to route them through `LOC16/17/18`.

**Confirmed by:** recompile produced zero `??` in the compiled `.md` for this file; `make build` passed.

**Notes:** This is a systemic, pre-existing gap, not something introduced by this session's edits. Beyond the two files named above, `Gov_and_Legal/un_decree_resolution_884.md.au` and `Graffiti_and_Informal/retinalia_proxy_clash.md.au` also have unresolved bare `CL*DEM`/`CL*REL`/`COMP` tokens and other missing roots — left unfixed as out-of-scope for this pass (only `kisangani_trade_agreement.md.au` was in scope). `COMP` (Shona complementizer "that") and per-class demonstrative tokens (`CL7DEM`→`ichi`, `CL9DEM`→`iyi`, `CL10REL`→`idzo`) turned out to be simple literal lexicon rows once traced through — they're looked up as plain ids since they appear bare/untagged in the `.md.au` source, not run through any morphology transform.
