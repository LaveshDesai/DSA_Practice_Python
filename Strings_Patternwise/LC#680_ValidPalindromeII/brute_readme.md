# LeetCode 680: Valid Palindrome II

## Approach 1: Brute Force

In this approach, I try removing each character from the string one by one.

After removing a character, I check whether the remaining string is a palindrome. If any modified string is a palindrome, I return `True`.

Since the problem allows removing at most one character, checking all possible removals guarantees the correct answer.

### Code

```python
class Solution:

    def isPalindrome(self, s: str) -> bool:

        def checkPalindrome(temp):
            return temp == temp[::-1]

        for i in range(len(s)):

            newString = s[:i] + s[i + 1:]

            if checkPalindrome(newString):
                return True

        return s == s[::-1]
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

Explanation:

```text
Remove 'c'

"abca" → "aba"
```

"aba" is a palindrome.

### Logic

- Remove one character at every possible index.
- Check whether the remaining string is a palindrome.
- If a palindrome is found, return `True`.
- If no removal works, check whether the original string is already a palindrome.

### Why It Works

The problem allows deleting at most one character.

By trying every possible deletion, we ensure that no valid solution is missed.

### Complexity

#### Time Complexity

```text
O(n) removals × O(n) palindrome check
```

```text
O(n²)
```

#### Space Complexity

```text
O(n)
```

A new string is created during every removal.

### Limitation

This approach performs many unnecessary palindrome checks and is inefficient for large inputs.

### Interview Follow-up

**Why is this considered brute force?**

→ Every possible character removal is attempted.

**Why is the time complexity O(n²)?**

→ For each of the `n` positions, a new string is created and checked for palindrome, both of which take O(n) time.

### Key Learning

Brute-force solutions help establish correctness first. Once the logic is verified, the problem can be optimized using the Two Pointers technique.
