# Missing Number in an Array

## Approach 2: Hashing

In this approach, I use a hash array to keep track of the numbers present in the given array.

Since the numbers range from `0` to `n`, I create a hash array of size `n + 1`. Every time a number appears in the array, I mark its position in the hash array.

After marking all numbers, I traverse the hash array and find the index whose value is still `0`. That index is the missing number.

### Code

```python
class Solution:
    def missingNumber(self, nums: list[int]) -> int:

        n = len(nums)

        hashArr = [0] * (n + 1)

        for i in range(n):
            hashArr[nums[i]] = 1

        for i in range(n + 1):
            if hashArr[i] == 0:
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

- Create a hash array of size `n + 1`.
- Mark every number present in the input array.
- Traverse the hash array.
- The index that is not marked represents the missing number.

### Dry Run

Input:

```python
nums = [3, 0, 1]
```

Initially:

```python
hashArr = [0, 0, 0, 0]
```

Mark the numbers:

```python
3 → hashArr[3] = 1
0 → hashArr[0] = 1
1 → hashArr[1] = 1
```

Hash Array:

```python
[1, 1, 0, 1]
```

Traverse:

```python
hashArr[2] = 0
```

Return:

```python
2
```

### Why Do We Create an Array of Size `n + 1`?

The given array contains numbers from:

```text
0 to n
```

There are:

```text
n + 1
```

possible numbers.

Example:

```python
nums = [3, 0, 1]
n = 3
```

Possible values:

```text
0, 1, 2, 3
```

So we need a hash array of size `4`.

### Why Does Hashing Work?

The index of the hash array represents the number itself.

For example:

```python
hashArr[5]
```

tells us whether the number `5` exists in the array.

This allows us to check the presence of a number in O(1) time.

### Complexity

- **Time Complexity: O(n)** → One traversal for marking and one traversal for finding the missing number.
- **Space Complexity: O(n)** → Extra hash array of size `n + 1` is used.

### Comparison

| Approach | Time Complexity | Space Complexity |
|-----------|----------------|------------------|
| Brute Force | O(n²) | O(1) |
| Hashing | O(n) | O(n) |
| Sum Formula (Optimal) | O(n) | O(1) |
| XOR (Optimal) | O(n) | O(1) |

### Improvement Over Brute Force

- No nested loops are required.
- Presence of elements can be checked in O(1) time.
- Reduces the time complexity from **O(n²)** to **O(n)**.

### Interview Follow-up

**Why do we need a hash array of size `n + 1`?**

→ Because the numbers range from `0` to `n`, giving a total of `n + 1` possible values.

**Why is hashing faster than brute force?**

→ Hashing allows direct access to an index instead of searching the entire array.

**What is the drawback of this approach?**

→ It requires O(n) extra space.

### Key Learning

Hashing is often used when we need fast presence checks. It improves time complexity significantly but usually requires additional memory.
