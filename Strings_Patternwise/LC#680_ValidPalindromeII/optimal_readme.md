# LeetCode 680: Valid Palindrome II

## Optimal Approach: Two Pointers

In this approach, I use two pointers to compare characters from both ends of the string.

- If the characters match, move both pointers inward.
- If a mismatch occurs, we are allowed to remove at most one character.
- Therefore, we check two possibilities:
  - Skip the left character.
  - Skip the right character.
- If either remaining substring is a palindrome, the answer is `True`.

### Code

```python
class Solution:

    def validPalindrome(self, s: str) -> bool:

        def checkPalindrome(i, j):

            while i < j:

                if s[i] != s[j]:
                    return False

                i += 1
                j -= 1

            return True

        i, j = 0, len(s) - 1

        while i < j:

            if s[i] != s[j]:
                return checkPalindrome(i + 1, j) or checkPalindrome(i, j - 1)

            i += 1
            j -= 1

        return True
```

### Example

Input:

```python
s = "abca"
```

Output:

```python
True
```

### Explanation

```text
abca
 ↑  ↑
 a == a

bc
↑ ↑
b != c
```

At the mismatch:

Option 1:

```text
Remove 'b'
→ "ca"
```

Not a palindrome.

Option 2:

```text
Remove 'c'
→ "ba"
```

For the actual indices checked:

```text
abca
```

Removing `'c'` produces:

```text
aba
```

which is a palindrome.

Therefore:

```python
True
```

### Logic

- Start with two pointers at both ends.
- Compare characters.
- If they match, move both pointers inward.
- If a mismatch occurs:
  - Skip the left character and check.
  - Skip the right character and check.
- If either check returns `True`, the string can become a palindrome after removing one character.

### Why Do We Check Both Possibilities?

Consider:

```python
s = "abca"
```

At the mismatch:

```text
b != c
```

We do not know which character is causing the problem.

Therefore we try:

```python
checkPalindrome(i + 1, j)
```

and

```python
checkPalindrome(i, j - 1)
```

If either substring is a palindrome, the answer is valid.

### Why Does This Work?

The problem allows removing **at most one character**.

Once the first mismatch is found, only one deletion is possible.

Therefore we only need to verify whether either of the remaining substrings forms a palindrome.

### Complexity

#### Time Complexity

```text
O(n)
```

- The main two-pointer traversal takes O(n).
- At most one additional palindrome check is performed.
- Overall complexity remains O(n).

#### Space Complexity

```text
O(1)
```

- Only pointers are used.
- No extra string is created.

### Comparison

| Approach | Time Complexity | Space Complexity |
|-----------|----------------|------------------|
| Brute Force (Try Every Deletion) | O(n²) | O(n) |
| Two Pointers (Optimal) | O(n) | O(1) |

### Improvement Over Brute Force

- No need to remove every character and create new strings.
- Only one mismatch needs special handling.
- Reduces time complexity from O(n²) to O(n).
- Reduces space complexity from O(n) to O(1).

### Interview Follow-up

**Why do we call both `checkPalindrome(i + 1, j)` and `checkPalindrome(i, j - 1)`?**

→ At the first mismatch, either need to be removed.

**Why do we stop at the first mismatch?**

→ The problem allows removing only one character. After the first mismatch, we immediately use our one allowed deletion.

**Why don't we create a new string?**

→ Creating new strings requires extra memory. Using indices allows the palindrome check to run in O(1) extra space.

### Key Learning

When a problem allows removing at most one character, the first mismatch is the only place where a decision is required. Using two pointers and checking both possibilities leads to an optimal O(n) solution.
