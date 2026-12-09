# Maximum Sum Subarray of Size K

## Approach 1: Brute Force

### Intuition

The first thing I need to determine is where my starting index `i` should stop.

Since the subarray size must always be exactly `k`, I cannot allow the subarray to go beyond the array boundary.

For a subarray starting at index `i`:

```python
[i, i + 1, i + 2, ..., i + k - 1]
```

The last valid starting index is:

```python
n - k
```

Therefore, `i` should run until:

```python
n - k + 1
```

Example:

```python
nums = [1, 4, 2, 10, 23]
k = 3
n = 5
```

Possible starting positions:

```text
i = 0 -> [1,4,2]
i = 1 -> [4,2,10]
i = 2 -> [2,10,23]
```

After that:

```text
i = 3
```

would require:

```text
[10,23,...]
```

which exceeds the array length.

That is why we use:

```python
for i in range(n - k + 1):
```

---

### Approach

For every valid starting position:

- Calculate the sum of the next `k` elements.
- Compare it with the current maximum sum.
- Update the maximum sum if a larger sum is found.

This guarantees that every subarray of size `k` is checked.

### Code

```python
class Solution:

    def maxSubArray(self, nums: list[int], k) -> int:

        n = len(nums)
        max_sum = float('-inf')

        for i in range(n - k + 1):

            curr_sum = 0

            for j in range(i, i + k):
                curr_sum += nums[j]

            max_sum = max(curr_sum, max_sum)

        return max_sum


s = Solution()
print(s.maxSubArray([1, 4, 2, 10, 23, 3, 1, 0, 20], 4))
```

### Example

Input:

```python
nums = [1, 4, 2, 10, 23, 3, 1, 0, 20]
k = 4
```

Output:

```python
39
```

### Explanation

Subarrays of size `4`:

```text
[1, 4, 2, 10]  -> 17
[4, 2, 10, 23] -> 39
[2, 10, 23, 3] -> 38
[10, 23, 3, 1] -> 37
[23, 3, 1, 0]  -> 27
[3, 1, 0, 20]  -> 24
```

Maximum Sum:

```text
39
```

### Logic

- Fix the starting position using `i`.
- Compute the sum of exactly `k` elements starting from `i`.
- Compare it with the maximum sum found so far.
- Repeat for all valid starting positions.

### Why Do We Use `n - k + 1`?

Because a subarray of size `k` requires:

```python
i + k - 1 < n
```

Solving for `i`:

```python
i <= n - k
```

Therefore:

```python
range(n - k + 1)
```

generates every valid starting position.

### Complexity

#### Time Complexity

Outer loop:

```text
O(n - k + 1)
```

Inner loop:

```text
O(k)
```

Overall:

```text
O((n - k + 1) × k)
```

In the worst case:

```text
O(n × k)
```

If:

```text
k ≈ n
```

then:

```text
O(n²)
```

### Space Complexity

```text
O(1)
```

Only a few variables are used:

```python
max_sum
curr_sum
i
j
```

### Limitation

Many elements are added repeatedly.

Example:

```text
[1,4,2,10]
[4,2,10,23]
```

The elements:

```text
4,2,10
```

are summed again even though they were already processed.

This repeated work makes the solution inefficient.

### Interview Follow-up

**Why does the outer loop run until `n - k + 1`?**

→ It ensures that every subarray contains exactly `k` elements without crossing the array boundary.

**Why is this considered a brute-force approach?**

→ The sum of every subarray is calculated from scratch.

**Can we avoid recalculating overlapping sums?**

→ Yes. Using the Sliding Window technique, we can reuse the previous sum and solve the problem in O(n) time.

### Comparison

| Approach | Time Complexity | Space Complexity |
|-----------|----------------|------------------|
| Brute Force | O(n × k) | O(1) |
| Sliding Window (Optimal) | O(n) | O(1) |

### Key Learning

Before solving a fixed-size window problem, always determine the valid range of starting indices. Once the brute-force solution is clear, Sliding Window can be used to eliminate repeated calculations and achieve linear time complexity.
