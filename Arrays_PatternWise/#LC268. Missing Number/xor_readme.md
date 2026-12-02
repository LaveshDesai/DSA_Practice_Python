# Missing Number in an Array

## Approach 4: XOR

In this approach, I use the XOR operation to find the missing number.

The main idea is:

- XOR all numbers from `0` to `n`.
- XOR all elements of the array.
- Equal numbers cancel each other because:

```text
a ^ a = 0
```

The only number left after all cancellations will be the missing number.

### Code

```python
class Solution:
    def missingNumber(self, nums: list[int]) -> int:

        n = len(nums)

        xor1 = 0
        xor2 = 0

        for i in range(n):
            xor2 ^= nums[i]
            xor1 ^= (i + 1)

        return xor1 ^ xor2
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

XOR of numbers from 1 to n:

```text
xor1 = 1 ^ 2 ^ 3
```

XOR of array elements:

```text
xor2 = 3 ^ 0 ^ 1
```

Final XOR:

```text
xor1 ^ xor2

= (1 ^ 2 ^ 3) ^ (3 ^ 0 ^ 1)

= 1 ^ 1 ^ 3 ^ 3 ^ 2

= 2
```

Result:

```python
2
```

### Why Does XOR Work?

XOR has two important properties:

```text
a ^ a = 0
```

```text
a ^ 0 = a
```

When we XOR all numbers from `0` to `n` and all numbers present in the array:

- Matching numbers cancel each other.
- Only the missing number remains.

### Why Do We Use `(i + 1)`?

The loop runs from:

```python
0 to n-1
```

but we need numbers from:

```text
1 to n
```

Therefore:

```python
xor1 ^= (i + 1)
```

generates:

```text
1 ^ 2 ^ 3 ^ ... ^ n
```

### Logic

- XOR all array elements.
- XOR all numbers from `1` to `n`.
- XOR the two results together.
- All common numbers cancel out.
- The remaining value is the missing number.

### Complexity

- **Time Complexity: O(n)** → The array is traversed once.
- **Space Complexity: O(1)** → No extra data structure is used.

### Comparison

| Approach | Time Complexity | Space Complexity |
|-----------|----------------|------------------|
| Brute Force | O(n²) | O(1) |
| Hashing | O(n) | O(n) |
| Sum Formula | O(n) | O(1) |
| XOR (Optimal) | O(n) | O(1) |

### Improvement Over Sum Formula

- Uses constant extra space.
- Avoids calculating the sum of large numbers.
- No risk of integer overflow in languages with fixed-size integers.
- But in python it doesn't cause any integer overflow, so both the methods are optimal.

### Interview Follow-up

**Why does `a ^ a` become 0?**

→ XOR of two identical numbers is always 0.

**Why does XOR help find the missing number?**

→ All existing numbers cancel out, leaving only the missing number.

**Why is XOR considered an optimal approach?**

→ It achieves O(n) time and O(1) space without using extra memory.

### Key Learning

Whenever a problem involves finding one missing or unique element in a range of numbers, XOR is a powerful technique because equal values cancel each other automatically.
