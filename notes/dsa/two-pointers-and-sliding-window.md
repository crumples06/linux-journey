# DSA: Two Pointers and Sliding Window

Source: weeks 24-25.

## Trapping rain water (two pointers)
Pointers at both ends, tracking the tallest bar seen on each side. Process the **shorter** current bar (right side on ties): add water using that side's max, move inward.
Why it works: a wall at least as tall is known to exist on the other side, so the shorter side alone sets the level.

## Count subarrays with fixed bounds
Count by right endpoint. Track last index of `minK`, of `maxK`, and of an out-of-range value:
`count += max(0, min(lastMin, lastMax) - lastBad)`

## Longest substring without repeats
Map char -> last index; on a repeat inside the window, jump `left` past it. Never move `left` backwards.

## Max consecutive ones (flip at most k zeros)
Only a larger window can improve the answer, so when over budget advance `left` once per step instead of shrinking fully. The final window size is the answer.

## Maximum points from cards (take k from the ends)
The untaken cards form one contiguous block of length `n-k`. Answer = total - minimum sum of that fixed-size window.

## Frequency of the most frequent element (only increments, at most k)
Sort. Cost to level a window = `nums[right] * size - windowSum`. While cost > k, drop from the left. Track the largest size.

## Minimum window subsequence
1. Forward: match `s2` through `s1` to find the earliest right end.
2. Backward from there: match `s2` in reverse to find the latest start.
3. Record, then restart from `start + 1`.
