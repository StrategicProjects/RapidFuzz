## R CMD check results

0 errors | 0 warnings | 0 notes

## Changes in this version

- Updated bundled rapidfuzz-cpp from v3.3.4 to v3.4.0 (upstream releases 3.3.5
  and 3.4.0): fixes undefined behavior from a negative shift in Levenshtein,
  strict aliasing violations in the SIMD vectors and the score cutoff
  calculation for Jaro/Jaro-Winkler; partial_ratio now runs in O(N^2).
- Max Bachmann and Adam Cohen, authors of the bundled rapidfuzz-cpp headers,
  are now listed as copyright holders in Authors@R, and the upstream MIT
  license notice ships in inst/COPYRIGHTS.

## Reverse dependencies

No reverse dependencies.
