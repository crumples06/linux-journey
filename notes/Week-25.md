# Week-25
*30/11/26 - 06/12/26*

## AWS IAM

Users, Groups, and Roles are called IAM Identities. IAM Policies are separated from the other entities above because they are not an IAM Identity. Instead, they are attached to IAM Identities so that the IAM Identity in question can perform its necessary function.

Priority Levels:
1. Explicit Deny: Denies access to a particular resource and this ruling cannot be overruled.
2. Explicit Allow: Allows access to a particular resource so long as there is not an associated Explicit Deny.
3. Default Deny (or Implicit Deny): IAM identities start off with no resource access. Access instead must be granted.

The AWS SDKs consist of libraries and sample code for various programming languages and platforms (for example, Java, Ruby, .NET, iOS, and Android). The SDKs provide a convenient way to create programmatic access to IAM and AWS.
Alternatively, I can also use the IAM Query API to make direct calls to the IAM service. IAM supports GET and POST requests for all actions.
Requests must be signed using an access key ID and a secret access key

## AWS DynamoDB
 DynamoDB is a fully managed NoSQL database service. DynamoDB delivers single-digit millisecond response times at any scale by automatically spreading data across servers.

• Table: a collection of items (like rows). No fixed schema beyond the key.
• Item: one record, a set of attributes (string, number, list, map, bool, binary). Items in the same table can have different attributes.
• Attribute: a name/value pair inside an item.
• Partition key: required. Hashed to decide which physical partition stores the item.
• Sort key: optional. Orders items that share a partition key, so range queries are cheap.
• Primary key: the partition key alone (simple), or partition key + sort key (composite).

How the data is stored
1.  The partition key goes through an internal hash function, which picks the partition.
2.  Inside a partition, items with the same partition key sit together, sorted by sort key.
3.  Every partition is replicated 3 times across 3 Availability Zones. A write is acknowledged once 2 of 3 replicas have it.
4.  Partitions split automatically as data or traffic grows.
5.  A hot partition (one key getting most of the traffic) causes throttling even if the table as a whole has spare capacity.

Two meanings of "key" to keep apart:
1.  Attribute names (UserID, OrderDate, Total) are the keys inside an item's dictionary.
2.  The partition key and sort key are two of those attributes, chosen at table creation as the item's identity. Their values are what DynamoDB uses to place and find the item.
Uniqueness: with a composite key, the partition key alone can repeat. Only the pair must be unique. With a partition-key-only table, the partition key itself must be unique.

Querying:
- Query with only the partition key returns every item under that key, sorted by sort key.
- Responses are capped at 1 MB; if there's more, you get a LastEvaluatedKey and must continue.
- Narrow with sort-key conditions, e.g. `begins_with(OrderDate, "2026-03")`.
- GetItem fetches exactly one item and needs the full primary key.
- Scan reads the whole table: fine for tiny practice tables, slow and costly for big ones.




## DSA

### Sliding Window

#### Longest Substring Without Repeating Characters
Given a string, find the length of the longest substring without duplicate characters.

I can create a hash map that stores the most recent index of each character. On a duplicate, move the left pointer directly past the previous occurrence of that character. I can keep track of the largest window size seen till now that is valid.

#### Max Consecutive Ones
Given a binary array an integer k, return the maximum number of consecutive 1's in the array if you can flip at most k 0's.
Once a valid window of size W exists, only a larger window can improve the answer. So instead of shrinking when the zero count exceeds k, slide the window: advance left once for each over-budget right, so both pointers move forward together and the size holds.

#### Maximum Points You Can Obtain from Cards
There is an array of positive numbers, i am only allowed to take a number either from the start or the end at one time. I can take 'k' numbers only. I need to povide the maximum sum of the numbers i can get.

Whatever k cards I pick from the ends, the cards I don't pick form a contiguous subarray of length `n - k` in the middle. Taking 2 cards from the left and 1 from the right (with `k = 3`) leaves one unbroken block, and the same holds for every left-right split.
The problem becomes: find the contiguous subarray of length `n - k` with the minimum sum, then subtract it from the total sum of all cards. That is a fixed-size sliding window over the array.

#### Frequency of the Most Frequent Element
I can only increment elements, never decrement. I get at most k total increments, and I want as many elements as possible to end up equal to the same value.

First, I sort the array. For a window `[left, right]`, raising every element to `nums[right]` (the largest in the window) costs `nums[right] * windowSize - windowSum`. Each element `nums[i]` needs `nums[right] - nums[i]` increments to reach the target; summing that over the window gives `nums[right] * windowSize` minus the sum of the window.

The window expands right one step at a time, adding the new element to the running sum. When the cost exceeds `k`, it shrinks from the left by removing `nums[left]` from the sum and advancing left. The largest window size reached is the answer.

#### Minimum Window Subsequence
Given strings `s1` and `s2`, return the minimum contiguous substring part of `s1`, such that `s2` is a subsequence of the part.

When a forward scan first completes a match of `s2`, the endpoint it lands on is the earliest possible right edge for that scan, but the left edge is often too far back. The start can be pushed rightward while `s2` is still a subsequence.
So, I run a 2-phase scan:
1. Forward pass: Scan right through `s1`, advancing a pointer into `s2` on each match. When the last character of `s2` matches, the current index is the right endpoint of a valid window.
2. Backward pass: From that endpoint, scan left through `s1`, matching `s2` in reverse. When the first character of `s2` matches, the current index is the rightmost start that still keeps `s2` a subsequence ending at that endpoint. That gives the shortest window for this endpoint.

After recording the tightened window, I restart the forward pass at `left + 1` and repeat until no further window exists.

### Prefix Sum

#### Range Addition
Given an integer `length` and an array `updates` where each `updates[i] = [startIdx_i, endIdx_i, inc_i]`, start with a zero array of size `length`. For each `update`, increment every element from `startIdx_i` to `endIdx_i` by `inc_i`. Return the final array.

Add `inc` at `start` and subtract `inc` at `end + 1`. That captures the entire update in O(1) time. After recording all updates this way, sweep from left to right while keeping a running sum. At each position, the running sum equals the total increment that applies to that index.

This method is called "difference array", I also saw it being used in 2D array problems.

#### Increment Submatrices by one
You are given a positive integer n, representing the size of an n x n matrix mat initialized with all 0's.
You are also given a 2D integer array queries. For each query queries[i] = [row1i, col1i, row2i, col2i], you should do the following operation:
Add 1 to every element in the submatrix with the top left corner (row1i, col1i) and the bottom right corner (row2i, col2i).

Process the matrix one row at a time. A query [row1, col1, row2, col2] affects row r only when row1 <= r <= row2, and when it does, it increments columns col1 through col2 in that row.

Incrementing a contiguous range of columns in a single row is a 1D range update, which a difference array handles efficiently. Instead of incrementing every element from col1 to col2, add 1 at position col1 and subtract 1 at position col2 + 1. After processing all queries for a row, one prefix sum pass recovers the actual values.


### Kadane's Algorithm
Technique used to solve the Maximum Subarray Problem in linear time.

At each element, compare `currentSum + nums[i]` against `nums[i]` alone, and take the larger. Equivalently: if the running sum is negative, discard it and start a new subarray with `nums[i]`, because any subarray that includes a negative prefix can be improved by dropping the prefix.
This keeps the running sum as large as possible.

```
def maxSubArray(nums: list[int]) -> int:
    currentSum = nums[0]
    maxSum = nums[0]

    for i in range(1, len(nums)):
        currentSum = max(nums[i], currentSum + nums[i])
        maxSum = max(maxSum, currentSum)
    
    return maxSum
```

Reframing it as DP makes the recurrence obvious and shows where the algorithm comes from.
Define `dp[i]` = the maximum sum of a contiguous subarray ending at index i.
`dp[i] = max(dp[i-1] + nums[i], nums[i])`
At each index, we have two choices: extend the best subarray ending at i-1 by appending nums[i], or start fresh at i with just nums[i] alone. We take whichever is larger.

**Return the actual subarray, not just the sum**
Track start and end indices alongside currentSum. Whenever currentSum resets to nums[i] alone (that is, when nums[i] > currentSum + nums[i]), update start = i. Whenever currentSum exceeds maxSum, save the current window as the best so far by setting maxStart = start and maxEnd = i. At the end, the answer is the subarray from maxStart to maxEnd.


