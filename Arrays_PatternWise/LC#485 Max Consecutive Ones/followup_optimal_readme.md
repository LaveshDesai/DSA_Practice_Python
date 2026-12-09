# Maximum Consecutive 0s or 1s

## Problem Statement

Given a binary array `arr[]` consisting only of `0`s and `1`s, find the maximum number of consecutive `0`s or consecutive `1`s present in the array.

### Example

Input:

```python
arr = [0, 1, 1, 0, 0, 0, 1, 1]
```

Output:

```python
3
```

Explanation:

```text
Consecutive 1s = 2
Consecutive 0s = 3
```

Maximum consecutive bits:

```text
3
```

---

## Optimal Approach: Single Traversal

In this approach, I maintain separate counters for consecutive `1`s and consecutive `0`s.

While traversing the array:

- If the current element is `1`:
  - Increase the count of consecutive `1`s.
  - Reset the count of consecutive `0`s.
  - Update the maximum consecutive `1`s.

- If the current element is `0`:
  - Increase the count of consecutive `0`s.
  - Reset the count of consecutive `1`s.
  - Update the maximum consecutive `0`s.

At the end, return the larger of the two maximum counts.

### Code

```python
class Solution:

    def maxConsecBits(self, arr):

        n = len(arr)

        max_one = 0
        max_zero = 0

        curr_sum1 = 0
        curr_sum0 = 0

        for i in range(n):

            if arr[i] == 1:

                curr_sum1 += 1
                max_one = max(curr_sum1, max_one)

                curr_sum0 = 0

            else:

                curr_sum0 += 1
                max_zero = max(curr_sum0, max_zero)

                curr_sum1 = 0

        if max_zero > max_one:
            return max_zero
        else:
            return max_one
```

### Example

Input:

```python
arr = [0, 1, 1, 0, 0, 0, 1, 1]
```

Output:

```python
3
```

### Dry Run

```text
Array = [0,1,1,0,0,0,1,1]
```

Processing:

```text
0 -> curr_sum0 = 1, max_zero = 1

1 -> curr_sum1 = 1, max_one = 1

1 -> curr_sum1 = 2, max_one = 2

0 -> curr_sum0 = 1

0 -> curr_sum0 = 2

0 -> curr_sum0 = 3, max_zero = 3

1 -> curr_sum1 = 1

1 -> curr_sum1 = 2
```

Final values:

```text
max_one  = 2
max_zero = 3
```

Answer:

```text
3
```

---

## Logic

- Maintain two running counts:
  - One for consecutive `1`s.
  - One for consecutive `0`s.
- Whenever a `1` appears:
  - Reset the `0` counter.
- Whenever a `0` appears:
  - Reset the `1` counter.
- Keep track of the maximum count for both bits.
- Return the larger value.

---

## Why Do We Reset the Opposite Counter?

When the current value is:

```python
1
```

the sequence of consecutive `0`s is broken.

Therefore:

```python
curr_sum0 = 0
```

Similarly, when the current value is:

```python
0
```

the sequence of consecutive `1`s is broken.

Therefore:

```python
curr_sum1 = 0
```

---

## Why Do We Maintain Two Counters?

The original LeetCode problem only asks for:

```text
Maximum Consecutive 1s
```

However, this GeeksforGeeks variation asks for:

```text
Maximum Consecutive 0s OR 1s
```

Therefore, we need:

```python
curr_sum1
curr_sum0
```

to track both possibilities independently.

---

## Complexity

### Time Complexity

```text
O(n)
```

The array is traversed exactly once.

### Space Complexity

```text
O(1)
```

Only a few variables are used:

```python
max_one
max_zero
curr_sum1
curr_sum0
```

---

## Comparison

| Problem | What We Track | Time Complexity |
|----------|--------------|----------------|
| LeetCode 485 | Consecutive 1s only | O(n) |
| This GFG Problem | Consecutive 0s and 1s | O(n) |

---

## Interview Follow-up

**Why can't we use only one counter?**

→ We need separate counts because the problem asks for both consecutive `0`s and consecutive `1`s.

**Why do we reset the opposite counter?**

→ A different bit breaks the current consecutive sequence.

**Can we solve this in less than O(n)?**

→ No. Every element must be examined at least once.

---

## Key Learning

This problem is a variation of **Maximum Consecutive Ones**. Instead of tracking only one bit, we track both `0`s and `1`s simultaneously and return the larger consecutive count.
