# LeetCode 53: Maximum Subarray

## Follow-up: Print the Maximum Subarray

## Optimal Approach: Kadane's Algorithm with Indices

In this approach, I use Kadane's Algorithm to find the maximum subarray sum in O(n) time.

To print the actual subarray, I keep track of:

- The starting index of the current subarray.
- The starting index of the answer.
- The ending index of the answer.

Whenever a better sum is found, I update the answer indices.

### Code

```python
class Solution:

    def maxSubArray(self, nums: list[int]) -> int:

        n = len(nums)

        max_sum = float('-inf')
        curr_sum = 0

        start = 0
        end = 0

        for i in range(n):

            if curr_sum == 0:
                start = i

            curr_sum += nums[i]

            if curr_sum > max_sum:

                max_sum = curr_sum
                ansStart = start
                ansEnd = i

            if curr_sum < 0:
                curr_sum = 0

        return [ansStart, ansEnd]
```

### Example

Input:

```python
nums = [-2,1,-3,4,-1,2,1,-5,4]
```

Output:

```python
[3, 6]
```

Subarray:

```python
[4, -1, 2, 1]
```

Maximum Sum:

```python
6
```

### Logic

- Maintain a running sum using Kadane's Algorithm.
- If the running sum becomes negative, reset it to `0`.
- Whenever a new maximum sum is found:
  - Store the starting index.
  - Store the ending index.
- The answer indices represent the maximum sum subarray.

### Why Do We Check `curr_sum == 0`?

```python
if curr_sum == 0:
    start = i
```

When the running sum becomes `0`, a new subarray may begin from the current index.

Therefore, we store:

```python
start = i
```

so that if a better sum is found later, we know where that subarray started.

### Why Do We Reset When `curr_sum < 0`?

```python
if curr_sum < 0:
    curr_sum = 0
```

A negative sum can only reduce future profits.

Example:

```text
-5 + 10 = 5
```

Instead:

```text
10
```

is always better.

Therefore, a negative prefix is discarded.

### How Are `ansStart` and `ansEnd` Updated?

Whenever:

```python
curr_sum > max_sum
```

we have found a better subarray.

So:

```python
ansStart = start
ansEnd = i
```

store the boundaries of the current best subarray.

### Dry Run

Input:

```python
[-2,1,-3,4,-1,2,1,-5,4]
```

Best subarray found:

```text
4 + (-1) + 2 + 1 = 6
```

Indices:

```text
3 to 6
```

Therefore:

```python
[3, 6]
```

### Complexity

#### Time Complexity

```text
O(n)
```

The array is traversed exactly once.

#### Space Complexity

```text
O(1)
```

Only a few variables are used:

```python
curr_sum
max_sum
start
ansStart
ansEnd
```

### Why Is This Optimal?

A brute-force solution would check every possible subarray:

```text
O(n²)
```

or

```text
O(n³)
```

depending on how the sum is calculated.

Kadane's Algorithm processes each element only once:

```text
O(n)
```

making it the optimal solution.

### Interview Follow-up

**Why do we store the start index when `curr_sum == 0`?**

→ A new subarray may begin from the current index after the previous sum becomes invalid.

**Why do we discard a negative running sum?**

→ A negative sum can only reduce the sum of any future subarray.

**Can Kadane's Algorithm also print the subarray?**

→ Yes. By storing the start and end indices whenever a new maximum sum is found.

### Key Learning

Kadane's Algorithm not only finds the maximum subarray sum in O(n) time but can also be extended to track the indices and print the actual maximum subarray.
