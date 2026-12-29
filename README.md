# Strsim

`hirsel.ai/strsim@1` is a standalone, zero-authority Unicode string similarity,
edit distance, and typo-suggestion library for Hirsel. It uses only `std@1` and
needs no grants. The minimum Hirsel version is 0.5.0.

All metrics operate over Unicode scalar values (`char`), never raw UTF-8 bytes.

## Quick start

Bind the package with `hirsel add hirsel.ai/strsim@1 --as strsim`.

```hirsel
fn did_you_mean(flag: String, known: List[String]) -> Option[strsim.Suggestion] {
    strsim.best_match(flag, known, 2)
}
```

## Fuzzy subsequences

Compile a query once with `strsim.fuzzy_pattern(query, ignore_case)`. Pass
the pattern and each candidate to `strsim.subsequence` for membership,
`strsim.fuzzy_score` for an optional score, or `strsim.fuzzy_match` to also
get the selected UTF-8 byte offsets in ascending order. Case-insensitive
matching compares one lowercase scalar per character.

The scorer follows the [fzf v2 default scheme](https://github.com/junegunn/fzf/blob/v0.60.3/src/algo/algo.go).
It rewards consecutive matches and word boundaries and charges more for
opening a gap than extending one. A linear subsequence scan rejects misses.
Scoring uses one column of memory proportional to the query length. Asking
for positions also stores links for winning character matches.

## Edit distances

* `strsim.levenshtein(a, b) -> u64`: minimum single-scalar insertions,
  deletions, and substitutions bit-parallel, 64 cells at a time.
* `strsim.normalized_levenshtein(a, b) -> f64`: normalized similarity in
  `[0.0, 1.0]` (`1.0` for identical or both-empty strings).
* `strsim.osa_distance(a, b) -> u64`: Optimal String Alignment (restricted
  Damerau-Levenshtein where each substring is edited at most once) in
  `O(min(m, n))` memory.
* `strsim.damerau_levenshtein(a, b) -> u64`: true unrestricted
  Damerau-Levenshtein distance, 64 rows at a time in linear space. A swap
  can span deletions or precede insertions, so `damerau_levenshtein("ca", "abc") == 2`.
  Long comparisons with a distance cutoff use a banded Zhao–Sahni table.
* `strsim.normalized_damerau_levenshtein(a, b) -> f64`: normalized similarity
  in `[0.0, 1.0]`.
* The three distances take `O(m * n)` time for the parts left after removing any
  common prefix and suffix, so long strings with one nearby change stay cheap.
* `strsim.hamming(a, b) -> Result[u64, strsim.Error]`: zero-allocation scalar
  Hamming distance, returning `Error(DifferentLengthArgs(left, right))` when
  the scalar lengths differ.

## Similarity metrics

* `strsim.jaro(a, b) -> f64`: Jaro similarity in `[0.0, 1.0]`, in
  `O(m + n)` time.
* `strsim.jaro_winkler(a, b) -> f64`: Jaro-Winkler similarity with standard
  prefix scale `0.1`, max prefix `4`, and threshold `0.7`.
* `strsim.jaro_winkler_with_prefix_scale(a, b, prefix_scale) -> f64`:
  Jaro-Winkler with configurable prefix scale (clamped to `[0.0, 0.25]`, with
  `NaN` treated as `0.0`).
* `strsim.sorensen_dice(a, b) -> f64`: bigram Sørensen-Dice coefficient
  ignoring Unicode whitespace scalars.

## Typo suggestions

* `strsim.suggest(query, candidates, max_distance, limit) -> List[strsim.Suggestion]`:
  ranks up to `limit` unique candidates within unrestricted Damerau-Levenshtein
  distance `max_distance`, breaking ties deterministically by ascending
  `distance` and then lexicographical `candidate`.
* `strsim.best_match(query, candidates, max_distance) -> Option[strsim.Suggestion]`:
  single-pass convenience helper returning the top ranked `Suggestion` (or
  `None`).

## Verification

```sh
hirsel fmt --check .
hirsel check .
hirsel test . --all --rerun
hirsel pack . --frozen -o /tmp/strsim-1.0.0.hpkg
hirsel audit . --frozen
```

See [NOTICES.md](NOTICES.md) for reference revisions and licenses.
