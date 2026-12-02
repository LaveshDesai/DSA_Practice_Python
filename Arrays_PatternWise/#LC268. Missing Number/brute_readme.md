# Missing Number in an Array

## Approach 1: Brute Force

In this approach, I check every number from `0` to `n` and verify whether it is present in the array.

For each number, I traverse the entire array. If the number is found, I mark it using a flag. If the number is not found after checking the whole array, that number is the missing element.

### Code

```python
class Solution:
    def missingNumber(self, nums: list[int]) -> int:

        n = len(nums)

        for i in range(n + 1):

            flag = 0

            for j in range(n):

                if nums[j] == i:
                    flag = 1
                    break

            if flag == 0:
                return i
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

### Logic

- The array contains numbers from `0` to `n`.
- One number is missing.
- Check every number from `0` to `n`.
- For each number, search the entire array.
- If the number is not found, return it as the missing number.

### Why Do We Use `n + 1`?

The array has `n` elements, but the numbers range from:

```text
0 to n
```

which means there are actually `n + 1` possible numbers.

Example:

```python
nums = [3, 0, 1]
```

Length:

```python
n = 3
```

Possible numbers:

```text
0, 1, 2, 3
```

There are 4 numbers (`n + 1`), and one of them is missing.

That's why we iterate:

```python
for i in range(n + 1):
```

### Why Do We Use a Flag?

The flag helps us determine whether the current number exists in the array.

Initially:

```python
flag = 0
```

Meaning:

```text
Number not found yet
```

If we find the number:

```python
flag = 1
```

After checking the entire array:

```python
if flag == 0:
    return i
```

This means the number was never found and is therefore the missing number.

### Dry Run

Input:

```python
nums = [3, 0, 1]
```

Check:

```text
i = 0 → Found
i = 1 → Found
i = 2 → Not Found
```

Return:

```python
2
```

### Complexity

- **Time Complexity: O(n²)** → For every number from `0` to `n`, we may scan the entire array.
- **Space Complexity: O(1)** → No extra data structure is used.

### Limitation

This approach performs many unnecessary comparisons because every number is searched separately.

### Interview Follow-up

**Why do we loop from `0` to `n`?**

→ The array contains numbers in the range `0` to `n`, with exactly one number missing.

**Why do we use a flag variable?**

→ It helps track whether the current number is present in the array.

**Why do we break after finding the number?**

→ Once the number is found, checking the remaining elements is unnecessary.

### Key Learning

Brute force solutions are useful for understanding the problem. Once the logic is clear, we can optimize it using hashing, summation, or XOR techniques.
