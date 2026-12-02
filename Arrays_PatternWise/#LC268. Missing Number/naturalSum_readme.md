# Missing Number in an Array

## Approach 3: Sum Formula

In this approach, I use the formula for the sum of the first `n` natural numbers.

The array contains numbers from `0` to `n` with one number missing.

- Calculate the expected sum of numbers from `0` to `n`.
- Calculate the actual sum of the array.
- The difference between the two sums is the missing number.

### Code

```python
class Solution:
    def missingNumber(self, nums: list[int]) -> int:

        n = len(nums)

        expectedSum = (n * (n + 1)) // 2
        actualSum = sum(nums)

        return expectedSum - actualSum
```

### Example

Input:

```python
nums = [3, 0, 1]
```

Output:

```python
2
```

### Dry Run

Input:

```python
nums = [3, 0, 1]
```

Length:

```python
n = 3
```

Expected Sum:

```python
(3 * 4) // 2 = 6
```

Actual Sum:

```python
3 + 0 + 1 = 4
```

Missing Number:

```python
6 - 4 = 2
```

### Logic

- Find the sum of numbers from `0` to `n`.
- Find the sum of all elements present in the array.
- The missing number is the difference between the two sums.

### Why Do We Use `(n * (n + 1)) // 2`?

This is the formula for the sum of the first `n` natural numbers.

```text
1 + 2 + 3 + ... + n
```

Formula:

```text
n × (n + 1)
-------------
      2
```

Since the array contains numbers from `0` to `n`, adding `0` does not affect the sum.

### Why Does This Work?

Only one number is missing from the range:

```text
0 to n
```

Therefore:

```text
Expected Sum - Actual Sum
```

will always give the missing number.

### Complexity

- **Time Complexity: O(n)** → Computing the array sum requires one traversal.
- **Space Complexity: O(1)** → No extra data structure is used.

### Comparison

| Approach | Time Complexity | Space Complexity |
|-----------|----------------|------------------|
| Brute Force | O(n²) | O(1) |
| Hashing | O(n) | O(n) |
| Sum Formula | O(n) | O(1) |
| XOR Approach | O(n) | O(1) |

### Improvement Over Hashing

- No additional array or hash structure is required.
- Uses constant extra space.
- Maintains linear time complexity.

### Interview Follow-up

**Why don't we need to check every number individually?**

→ The total sum already contains information about all numbers from `0` to `n`.

**Why do we use integer division `//`?**

→ The sum formula should return an integer value.

**What is the drawback of this approach in some languages?**

→ Integer overflow can occur for very large values of `n`. This is not an issue in Python because integers have arbitrary precision.

### Key Learning

Whenever the problem involves numbers from a fixed range with exactly one missing value, consider using mathematical formulas before thinking about nested loops or hashing.
