# DSA: Arrays, Strings, Hashing

Source: weeks 22-24. Related: `two-pointers-and-sliding-window.md`, `prefix-sum-and-kadane.md`, `bit-manipulation.md`.

## First questions
- Can it be done in one pass, or does it need several?
- Would two (or three) pointers work? Common for arrays and strings.
- Am I counting occurrences? Use a hash map (Python `dict`; "hash table" is the same idea).

## Boyer-Moore voting (majority element)
- Keep a candidate and a counter: same element +1, different -1; at 0 the next element becomes the candidate.
- **Verify with a second pass** unless a majority is guaranteed.
- **n/3 variant:** two candidates, two counters. An element matching neither, with both counters non-zero, decrements both. Always verify counts.

## KMP
Efficient string pattern matching. *My notes have only this definition; the prefix-table mechanics still need writing up.*

## Encode/decode TinyURL
Random 6-character code per URL, two maps (URL -> code, code -> URL), prefix such as `http://tinyurl/`. Regenerate if a random code already exists.

## Reorganize string (no two adjacent equal)
Count frequencies; place the most frequent at even indices first, then fill the rest. Impossible if its count > `(n+1)//2`.
- 26-slot array (`ord(c) - ord('a')`): O(1) space, lowercase only.
- `Counter(s)`: handles any characters.

## Longest consecutive sequence, O(n)
Put everything in a set. Start counting only at `x` where `x-1` is absent, then walk up.
Rule of thumb: if the next state is forced (no max/min over choices), it's traversal, not DP.

## Good ways to split a string
Count split points where left and right have equal numbers of distinct characters: build prefix and suffix distinct counts, then compare at each split.

## Minimum deletions for unique frequencies
Sort frequencies descending. Each must be **below the previous kept value**, not just different from an equal neighbour, and never below 0.
```python
def min_deletions(s: str) -> int:
    deletions, limit = 0, len(s)
    for f in sorted(Counter(s).values(), reverse=True):
        keep = min(f, limit)
        deletions += f - keep
        limit = max(keep - 1, 0)
    return deletions
```
(`from collections import Counter`)
