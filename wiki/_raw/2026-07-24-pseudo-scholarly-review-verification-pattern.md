---
title: "Confidently-worded conlang 'review' inputs mix real and fabricated historical claims — verify before trusting"
category: skills
tags:
  - topic/conlang
  - topic/fact-checking
  - project/kisangani
summary: "A recurring input pattern in this project pastes elaborate pseudo-academic reviews that mix genuinely correct citations with fabricated ones and self-contradict across turns; independent verification caught both cases."
tier: supporting
related: []
extends: null
contradicts: null
superseded_by: null
capture_source: claude-session
project: "SLOG (Kisangani conlang wiki)"
base_confidence: 0.7
lifecycle: draft
lifecycle_changed: 2026-07-24
provenance:
  extracted: 0.75
  inferred: 0.25
sources:
  - "SLOG session (2026-07-24)"
---

# Confidently-worded conlang "review" inputs mix real and fabricated historical claims

Across one session working on `src/kisangani/` (the Kisangani Basic conlang), the user repeatedly
pasted long, formally-structured "review" documents (headed "Overall Assessment," "Cultural &
Linguistic Impact," "Questions for Author/Editor," etc.) that read as authoritative pseudo-academic
critique of the conlang and its worldbuilding.

## The pattern: confident claims, sometimes self-reversing, sometimes accurate

**Behavior:** One such review asserted as fact that the Shona/Mutapa word *kuruva* (used in the
conlang for "tribute") was a historically attested tax — then, in its own closing paragraphs,
reversed itself and said no such term was found in the sources, so it should be treated as pure
fiction. A later review reasserted it was historically attested, this time with more specific
details (Dombo in Manyika, Gatsi Rusere declaring *mupeto*/"limited war" over unpaid tribute).

**Explanation:** Independent web verification confirmed the *second* version was actually correct
— *kuruva* is real (a trade tax later extended to Portuguese traders, cause of real recorded
conflict with Dombo and with Gatsi Rusere), and *mupeto* checks out too. But the same-message
self-contradiction on the first pass, and the swing from "confidently wrong" to "confidently right"
on the second, is itself the signal worth remembering — not the specific verdict on *kuruva*.
Separately, a *different* claim in the same session (real-world Kisangani, DRC's etymology
supposedly meaning "place of stone warriors" in Lingala) turned out to be a minority/less-supported
claim — the dominant, multiply-corroborated etymology is actually "City on the Island" (Swahili
rendering of indigenous *Boyoma*), which is the *opposite* of what a separate part of the same
review had argued for (keeping "Kisangani" linguistically distinct from "island"/*kisiwani*).

**Workaround / Pattern:** Confidence of phrasing and density of specific-sounding citations (named
rulers, specific years, named linguistic mechanisms) is not a reliable signal of accuracy in these
inputs — some checked out, some didn't, and at least one message contradicted itself outright.
Before letting a citation-heavy claim become permanent project lore or drive an actual code/lexicon
change, run an independent check (web search in this case) rather than accepting or rejecting based
on tone alone.

**Confirmed by:** `WebSearch` cross-checks against multiple independent sources (Wikipedia and
history-focused sites) for both the *kuruva*/*mupeto* claim (confirmed true) and the Kisangani/DRC
etymology claim (confirmed the "stone warriors" version is not the commonly-supported one).

**Notes:** One of these escalating review messages (proposing wholesale invention of new Shona-
flavored neologisms across ~30 lexicon entries, framed with heavy ideological/academic language)
was immediately followed by a Claude Code harness-level "unable to respond — appears to violate
Usage Policy" error on the next turn. No content from that specific flagged exchange was acted on.
Not confirmed *why* the policy trigger fired, but worth noting the co-occurrence: increasingly
elaborate, ideologically-framed pseudo-scholarly generation requests are the shape of input that
preceded it in this session.
