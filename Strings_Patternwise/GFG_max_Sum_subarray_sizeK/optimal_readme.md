  # Maximum Sum Subarray of Size K

## Optimal Approach: Sliding Window

### Intuition

In the brute-force approach, for every subarray of size `k`, we calculated the sum from scratch.

Example:

```text
[1, 4, 2, 10]
[4, 2, 10, 23]
```

Notice that most elements overlap.

```text
4, 2, 10
```

are common in both subarrays.

Recalculating their sum again and again is unnecessary.

Instead, we can:

- Add the new element entering the window.
- Remove the old element leaving the window.

This idea is called the **Sliding Window Technique**.

### Approach

1. Calculate the sum of the first window of size `k`.
2. Store it as the initial maximum sum.
3. Slide the window one position at a time:
   - Add the new element entering the window.
   - Remove the old element leaving the window.
4. Update the maximum sum whenever a larger window sum is found.

### Code

```python
class Solution:

    def maxSubarraySum(self, arr, k):

        n = len(arr)

        window_sum = 0

        # Sum of first window
        for i in range(k):
            window_sum += arr[i]

        max_sum = window_sum

        # Slide the window
        for j in range(k, n):

            window_sum += arr[j]
            window_sum -= arr[j - k]

            max_sum = max(window_sum, max_sum)

        return max_sum
```

### Example

Input:

```python
arr = [1, 4, 2, 10, 23, 3, 1, 0, 20]
k = 4
```

Output:

```python
39
```

### Dry Run

First window:

```text
[1, 4, 2, 10]
```

Sum:

```text
17
```

---

Slide one step:

```text
[4, 2, 10, 23]
```

Instead of recalculating:

```python
17 + 23 - 1 = 39
```

---

Slide again:

```text
[2, 10, 23, 3]
```

```python
39 + 3 - 4 = 38
```

---

Continue until the end of the array.

Maximum sum:

```text
39
```

### Why Do We Compute the First Window Separately?

```python
for i in range(k):
    window_sum += arr[i]
```

The sliding window technique needs an initial window sum before it can start sliding.

This loop calculates the sum of the first valid subarray of size `k`.

### Why Do We Add `arr[j]`?

```python
window_sum += arr[j]
```

When the window moves one step forward, a new element enters the window.

Example:

```text
[1, 4, 2, 10]
```

becomes:

```text
[4, 2, 10, 23]
```

The new element entering is:

```text
23
```

so we add it.

### Why Do We Remove `arr[j-k]`?

```python
window_sum -= arr[j-k]
```

When the window moves forward, the oldest element leaves the window.

Example:

```text
[1, 4, 2, 10]
```

becomes:

```text
[4, 2, 10, 23]
```

The element leaving is:

```text
1
```

so we subtract it.

### Why Does This Work?

Every window differs from the previous window by only:

- One element entering.
- One element leaving.

Therefore:

```python
new_window_sum
=
old_window_sum
+ entering_element
- leaving_element
```

This avoids recomputing the entire sum.

### Complexity

#### Time Complexity

First window:

```text
O(k)
```

Sliding the window:

```text
O(n - k)
```

Overall:

```text
O(k) + O(n - k)
```

which simplifies to:

```text
O(n)
```

### Space Complexity

```text
O(1)
```

Only a few variables are used:

```python
window_sum
max_sum
j
```

### Comparison

| Approach | Time Complexity | Space Complexity |
|-----------|----------------|------------------|
| Brute Force | O(n × k) | O(1) |
| Sliding Window (Optimal) | O(n) | O(1) |

### Improvement Over Brute Force

- Avoids recalculating the sum of overlapping elements.
- Processes each element only once.
- Reduces the time complexity from **O(n × k)** to **O(n)**.

### Interview Follow-up

**Why is Sliding Window applicable here?**

→ The subarray size is fixed (`k`), making it ideal for a sliding window.

**Why don't we recalculate the sum for every window?**

→ Most elements overlap between consecutive windows, so reusing the previous sum is more efficient.

**When should we think of Sliding Window?**

→ Whenever the problem involves a contiguous subarray or substring of fixed size.

### Key Learning

Whenever a problem asks for a fixed-size contiguous subarray, Sliding Window is usually the first optimization to consider because it eliminates repeated calculations and often reduces the complexity to O(n).
