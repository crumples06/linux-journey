# DSA: Prefix Sum, Difference Arrays, Kadane

Source: week 25.

## Difference array (range updates)
For each `[start, end, inc]`: `d[start] += inc`, and `d[end+1] -= inc` if `end+1` is inside the array. A running sum gives the final values. Each update is O(1).

## Increment submatrices
Apply the 1D difference array to every row the query covers (`col1` and `col2+1`), then prefix-sum each row.

## Kadane (maximum subarray, O(n))
DP view: `dp[i] = max(dp[i-1] + nums[i], nums[i])`. A negative running sum is dropped.
```python
def maxSubArray(nums: list[int]) -> int:
    currentSum = maxSum = nums[0]
    for x in nums[1:]:
        currentSum = max(x, currentSum + x)
        maxSum = max(maxSum, currentSum)
    return maxSum
```
To return the subarray: set `start = i` whenever you start fresh; when `currentSum > maxSum`, save `start` and `i`.
