# Changelog

## RapidFuzz 1.2.0

CRAN release: 2026-12-15

### Minor Changes

- Updated the bundled `rapidfuzz-cpp` C++ library from v3.3.4 to
  **v3.4.0** (upstream releases 3.3.5 and 3.4.0):
  - Fixed a negative shift in Levenshtein that caused undefined
    behavior.
  - Fixed strict aliasing violations in the SIMD vectors.
  - Fixed issues with the score cutoff calculation for Jaro and
    Jaro-Winkler.
  - `partial_ratio` now uses a semi-local LCS, with O(N²) instead of
    O(N³) runtime.
  - Improved performance for non-`char` string types and added a SIMD
    backend for ARM NEON.
- **Credit.** The package is an R binding to
  [rapidfuzz-cpp](https://github.com/rapidfuzz/rapidfuzz-cpp) by Max
  Bachmann, whose headers it bundles. Max Bachmann and Adam Cohen are
  now listed as copyright holders (`cph`) in `Authors@R`; the
  rapidfuzz-cpp MIT license notice ships in `inst/COPYRIGHTS`; the
  `LICENSE` copyright holder now reads “RapidFuzz (R package) authors”;
  and the description, README and website state the lineage and that the
  package is not affiliated with or endorsed by the RapidFuzz project.
  The README no longer embeds the upstream project’s logo.

## RapidFuzz 1.1.1

CRAN release: 2026-08-31

### Minor Changes

- Updated the bundled `rapidfuzz-cpp` C++ library from v3.3.3 to
  **v3.3.4**:
  - Fixed a potential out-of-bounds access inside
    `Editops::remove_subsequence`.
  - Added missing standard library includes.

## RapidFuzz 1.1.0

CRAN release: 2026-04-07

### Major Changes

- Updated the bundled `rapidfuzz-cpp` C++ library from v3.0.x to
  **v3.3.3**, bringing performance improvements and bug fixes from
  upstream:
  - Fixed `WRatio` for a length ratio of exactly 8.0.
  - Added C++11 and C++14 compatibility in the upstream library.
  - Improved calculation of minimum score inside `partial_ratio` to skip
    more alignments.
  - Fixed incorrect score calculation for SIMD implementations of
    Levenshtein and OSA on 32-bit systems.
  - Banded implementation of LCS/Indel for faster runtime with
    `score_cutoff`.

### New Features

- Added three new fuzzy matching functions from the upstream library:
  - [`fuzz_partial_token_sort_ratio()`](https://strategicprojects.github.io/RapidFuzz/reference/fuzz_partial_token_sort_ratio.md):
    combines token sorting with partial ratio matching.
  - [`fuzz_partial_token_set_ratio()`](https://strategicprojects.github.io/RapidFuzz/reference/fuzz_partial_token_set_ratio.md):
    combines token set comparison with partial ratio matching.
  - [`fuzz_partial_token_ratio()`](https://strategicprojects.github.io/RapidFuzz/reference/fuzz_partial_token_ratio.md):
    returns the maximum of `partial_token_set_ratio` and
    `partial_token_sort_ratio`.
- [`extract_matches()`](https://strategicprojects.github.io/RapidFuzz/reference/extract_matches.md)
  now supports additional scorers: `"TokenSortRatio"`,
  `"TokenSetRatio"`, `"TokenRatio"`, `"QRatio"`,
  `"PartialTokenSortRatio"`, `"PartialTokenSetRatio"`, and
  `"PartialTokenRatio"`, in addition to the existing `"WRatio"`,
  `"Ratio"`, and `"PartialRatio"`.

### Improvements

- Added [cli](https://cli.r-lib.org) package integration for formatted
  startup messages.
- Updated package documentation and website.

### Authors

- Added Marcos Wasiliew and Carlos Amorim as package authors.

------------------------------------------------------------------------

## RapidFuzz 1.0

CRAN release: 2024-12-05

- Initial CRAN submission.
