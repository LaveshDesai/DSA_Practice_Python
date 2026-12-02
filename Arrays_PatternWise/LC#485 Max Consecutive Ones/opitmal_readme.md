# LeetCode 485: Max Consecutive Ones

## Optimal Approach: Count Consecutive Ones

In this approach, I traverse the array once and keep track of the current streak of consecutive `1`s.

- If the current element is `1`, increment the count.
- Update the maximum count seen so far.
- If the current element is `0`, reset the count to `0`.

At the end, the maximum count represents the longest sequence of consecutive ones.

### Code

```python
class Solution:

    def findMaxConsecutiveOnes(self, nums: list[int]) -> int:

        max_one = 0
        count = 0

        n = len(nums)

        for i in range(n):

            if nums[i] == 1:

                count += 1
                max_one = max(max_one, count)

            else:
                count = 0

        return max_one
```

### Example

Input:

```python
nums = [1, 1, 0, 1, 1, 1]
```

Output:

```python
3
```

### Logic

- Start with `count = 0` and `max_one = 0`.
- Whenever a `1` is encountered:
  - Increase the current count.
  - Update the maximum count if needed.
- Whenever a `0` is encountered:
  - Reset the current count to `0`.
- Continue until the end of the array.

### Dry Run

Input:

```python
[1, 1, 0, 1, 1, 1]
```

Process:

```text
1 → count = 1, max_one = 1
1 → count = 2, max_one = 2
0 → count = 0
1 → count = 1, max_one = 2
1 → count = 2, max_one = 2
1 → count = 3, max_one = 3
```

Output:

```python
3
```

### Why Does Resetting the Count Work?

A consecutive sequence is broken when a `0` appears.

Example:

```text
1 1 1 0 1
```

The `0` separates the two groups of `1`s, so we must start counting again after the `0`.

### Complexity

- **Time Complexity: O(n)** → The array is traversed exactly once.
- **Space Complexity: O(1)** → Only two variables (`count` and `max_one`) are used.

### Interview Follow-up

**Why do we update `max_one` inside the loop?**

→ A longer sequence of consecutive `1`s can appear at any position in the array.

**Why do we reset `count` when we encounter a `0`?**

→ A `0` breaks the consecutive sequence of `1`s.

**Can this problem be solved in less than O(n) time?**

→ No. Every element must be checked at least once to determine the longest sequence.

### Key Learning

Whenever a problem asks for the longest consecutive sequence, maintaining a running count and resetting it when the sequence breaks is often an efficient solution.
