## 0.1.1

- Fixed missed matches when a Hangul syllable and its conjoining final are
  encoded separately. Masking now covers both source characters and keeps
  the original UTF-16 offsets.
- Reduced repeated scanning on long inputs with many allowlist or literal
  matches, without changing which occurrences are filtered.
- Replaced the sources for 11 dictionary entries without changing matches.

## 0.1.0

First release.

- Added a browser demo built directly against the strict package API, with
  website sources included in the package archive and deployment through
  GitHub Pages.
- Added immutable synchronous APIs for profanity detection, detailed matches,
  masking, and constructor-only dictionary customization.
- Added conservative Korean evasion handling with exact UTF-16 source spans,
  ASCII word boundaries, occurrence-scoped allowlists, and deterministic
  overlap ordering.
- Added a small strict bundled dictionary and a separately imported lenient
  dictionary, generated deterministically from reviewed source records.
- Added explicit third-party data provenance and licensing notices. Some
  reviewed candidate material has unknown upstream license and provenance;
  see `THIRD_PARTY_NOTICES.md` before redistribution.
