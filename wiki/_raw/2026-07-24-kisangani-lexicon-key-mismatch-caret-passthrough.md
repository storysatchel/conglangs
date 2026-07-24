---
title: "Audition conlang: lexicon key/tag mismatch fallbacks, and ^ literal passthrough for proper nouns"
category: skills
tags:
  - topic/conlang
  - topic/toolchain
  - project/kisangani
summary: "(KEY??) fallbacks can be a lexicon id/gloss-tag mismatch rather than a missing translation; ^Word is the idiomatic proper-noun fix, not a self-mapping lexicon row."
tier: supporting
related: []
extends: null
contradicts: null
superseded_by: null
capture_source: claude-session
project: "SLOG (Kisangani conlang wiki)"
base_confidence: 0.85
lifecycle: draft
lifecycle_changed: 2026-07-24
provenance:
  extracted: 0.9
  inferred: 0.1
sources:
  - "SLOG session (2026-07-24)"
---

# Audition conlang: lexicon key/tag mismatch fallbacks, and `^` literal passthrough for proper nouns

Findings from debugging persistent `(kisangani??)` / `(altair??)` fallback markers across many
`src/kisangani/` compiled `.md` files, per the real spec at `.agents/skills/audition/SKILL.md`.

## `(KEY??)` can mean "wrong lexicon id," not "missing translation"

**Problem:** Many `.au` sample files used the gloss tags `kisangani` and `altair` and rendered as
bare fallbacks `(kisangani??)` / `(altair??)` in compiled `.md` output, across most of the corpus.

**Root cause:** `lexicon.csv` already had rows for these concepts, just under the wrong `id`:
`kisangani_fleet,kisangani,,` and `altair_system,altair,,`. The translation column was right, but
the lookup key didn't match the plain `kisangani`/`altair` tags actually used in every `.au`
source. Grepped the whole repo first to confirm `kisangani_fleet`/`altair_system` weren't used as
exact tags anywhere else, then renamed the two rows to plain `kisangani`/`altair` — that alone
cleared the fallback everywhere the lowercase tag was used, with zero `.au` edits.

**Fix pattern:** When Audition output shows `(KEY??)`, don't assume "lexicon entry missing" —
check whether the concept already exists in `lexicon.csv` under a more specific/different id than
what's used in the `.au` gloss tags. `grep "^KEY,"` misses this since the id literally isn't
`KEY` — grep the *translation* column instead (`grep ",KEY,"`) to find orphaned/misnamed rows.

**Confirmed by:** `make build` (full-tree recompile) ran clean; grepping
`(kisangani??)`/`(altair??)` across `src/kisangani/**/*.md` afterward returned zero hits.

## Lexicon lookup is exact-string and case-sensitive

**Behavior:** Fixing the lowercase `kisangani`/`altair` fallback did not fix
`Gov_and_Legal/kisangani_trade_agreement.md.au`, which uses a capitalized `Kisangani` tag and still
showed `(Kisangani??)`.

**Explanation:** A lexicon row for `kisangani` does not satisfy a gloss tag of `Kisangani` — no
case-folding happens in the lookup.

**Workaround / Pattern:** For proper nouns (state/planet/faction/person names), the project's own
`.agents/skills/audition/SKILL.md` documents a `^` prefix for literal passthrough (`^Arwen` compiles
unchanged) — this is the intended mechanism, not a self-mapping lexicon row
(`Kisangani,Kisangani,,`, which is a bit of a lexicon smell — not a real translation). Editing the
`.au` source to `^Kisangani`, `^Jove`, `^New ^Kinshasa` (multi-word literals need `^` on *each*
word — `^New Kinshasa` alone left `Kinshasa` unresolved) cleared those fallbacks with zero
`lexicon.csv` changes. Prefer this for names over adding tautological lexicon entries.

**Confirmed by:** `make build` + grep — `Kisangani`, `Jove`, `New`, `Kinshasa` no longer appear in
the file's remaining `??` list; only genuine missing-vocabulary keys (`guild`, `commerce`,
`federated`, etc. — a separate, much larger fill task) remained.

## Audition's documented `??` error-signature taxonomy (from `.agents/skills/audition/SKILL.md`)

Useful for triaging fast instead of guessing at the cause:
- `(KEY??)` — bare fallback: missing lexicon entry, OR (per above) a key/tag mismatch.
- `prefix(KEY??)` (e.g. `n(guild??)`, `ki(resort??)`) — morphology engine succeeded (noun-class/
  verbal prefix applied correctly), only the root itself is missing from the lexicon. Strong
  signal the fix is purely "add vocabulary," not a tagging/routing bug.
- `((TAG??)#EXT??)` — multi-tag stack failed to resolve in `morphology.yaml`; unrelated to
  vocabulary.
- `.class(??)` — concord/agreement suffix lost its governing head noun.
