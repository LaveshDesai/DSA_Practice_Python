# LeetCode 647: Palindromic Substrings

## Approach 1: Brute Force

In this approach, I generate every possible substring and check whether it is a palindrome.

If a substring is a palindrome, I increase the count.

At the end, the count represents the total number of palindromic substrings in the string.

### Code

```python
class Solution:

    def countSubstrings(self, s: str) -> int:

        def checkPalindrome(temp):

            i, j = 0, len(temp) - 1

            while i < j:

                if temp[i] != tempreturn False

                i += 1
                j -= 1

            return True

        count = 0
        n = len(s)

        for i in range(n):

            for j in range(i, n):

                substring = s[i:j + 1]

                if checkPalindrome(substring):
                    count += 1

        return count
```

### Example

Input:

```python
s = "aaa"
```

Output:

```python
6
```

### Explanation

Palindromic substrings:

```text
"a"
"a"
"a"
"aa"
"aa"
"aaa"
```

Count:

```text
6
```

### Logic

- Generate all possible substrings using two loops.
- Check whether each substring is a palindrome.
- If it is a palindrome, increase the count.
- Return the final count.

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
s = "abcde"
```

```python
s[1:3]
```

Output:

```python
"bc"
```

To include index `j`, we write:

```python
s[i:j+1]
```

### Dry Run

Input:

```python
s = "aba"
```

Generated substrings:

```text
a
ab
aba
b
ba
a
```

Palindromes:

```text
a
aba
b
a
```

Count:

```text
4
```

### Complexity

#### Time Complexity

Generating all substrings:

```text
O(n²)
```

Checking each substring:

```text
O(n)
```

Overall:

```text
O(n² × n)
```

```text
O(n³)
```

#### Space Complexity

```text
O(n)
```

The substring created using:

```python
s[i:j+1]
```

can take up to O(n) space.

### Limitation

This approach checks every possible substring and performs many repeated palindrome checks, making it inefficient for larger strings.

### Comparison

| Approach | Time Complexity | Space Complexity |
|-----------|----------------|------------------|
| Brute Force | O(n³) | O(n) |
| Expand Around Center (Optimal) | O(n²) | O(1) |

### Interview Follow-up

**Why is this considered brute force?**

→ Every possible substring is generated and checked individually.

**Why is the time complexity O(n³)?**

→ There are O(n²) substrings, and checking each substring can take O(n) time.

**Can we avoid generating all substrings?**

→ Yes. The Expand Around Center technique directly counts palindromes without creating every substring.

### Key Learning

Brute-force solutions are useful for understanding the problem, but generating every substring is expensive. Expanding around the center avoids unnecessary work and significantly improves performance.
