# LeetCode 5: Longest Palindromic Substring

## Approach 1: Brute Force

In this approach, I generate every possible substring and check whether it is a palindrome.

For every substring:

- Check if it is a palindrome using two pointers.
- If it is a palindrome and its length is greater than the current longest palindrome, update the result.

At the end, the result contains the longest palindromic substring.

### Code

```python
class Solution:

    def longestPalindrome(self, s: str) -> str:

        def checkPalindrome(s, i, j):

            while i < j:

                if s[i] != sreturn False

                i += 1
                j -= 1

            return True

        result = ""

        n = len(s)

        for i in range(n):
            for j in range(i, n):

                if checkPalindrome(s, i, j):

                    if (j - i + 1) > len(result):
                        result = s[i:j + 1]

        return result
```

### Example

Input:

```python
s = "babad"
```

Output:

```python
"bab"
```

or

```python
"aba"
```

Both are valid answers.

### Logic

- Generate all possible substrings using two loops.
- Check whether each substring is a palindrome.
- Keep track of the longest palindrome found so far.
- Return the longest palindromic substring.

### Why Do We Use `j - i + 1`?

This expression gives the length of the current substring.

Example:

```python
s = "babad"
```

Consider:

```python
i = 1
j = 3
```

Substring:

```python
"aba"
```

Length Calculation:

```python
j - i + 1
= 3 - 1 + 1
= 3
```

Without `+1`:

```python
3 - 1 = 2
```

which would be incorrect.

Therefore:

```python
j - i + 1
```

is used to calculate the length of a substring.

### Why Do We Use `s[i:j+1]`?

In Python:

```python
s[start:end]
```

includes:

```python
start
```

but excludes:

```python
end
```

Example:

```python
s = "babad"
```

If:

```python
i = 1
j = 3
```

Then:

```python
s[1:3]
```

gives:

```python
"ab"
```

because index `3` is excluded.

To include index `j`, we write:

```python
s[i:j+1]
```

which gives:

```python
"aba"
```

### Dry Run

Input:

```python
s = "babad"
```

Palindromic substrings:

```text
b
a
b
a
d
bab
aba
```

Longest palindrome found:

```text
bab
```

Return:

```python
"bab"
```

### Complexity

#### Time Complexity

```text
O(n²) substrings
```

For each substring, palindrome checking takes:

```text
O(n)
```

Therefore:

```text
O(n² × n)
```

```text
O(n³)
```

### Space Complexity

```text
O(1)
```

Ignoring the output string.

Only a few variables are used during computation.

### Limitation

This approach checks every possible substring and is very slow for large strings.

### Interview Follow-up

**Why is this considered brute force?**

→ Every possible substring is generated and checked individually.

**Why do we use `j - i + 1` instead of `j - i`?**

→ Both indices are included in the substring length calculation.

**Why do we use `s[i:j+1]`?**

→ Python slicing excludes the ending index, so `j + 1` is needed to include the character at index `j`.

### Comparison

| Approach | Time Complexity | Space Complexity |
|-----------|----------------|------------------|
| Brute Force | O(n³) | O(1) |
| Expand Around Center (Optimal) | O(n²) | O(1) |

### Key Learning

When dealing with substring problems, nested loops are often used to generate all possible substrings. However, generating every substring can be expensive, so more optimized approaches are usually preferred.
