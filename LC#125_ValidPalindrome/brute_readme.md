# LeetCode 125: Valid Palindrome

## Approach 1: Reverse String Comparison (Brute Force)

In this approach, I first create a clean string by:

- Converting all characters to lowercase.
- Removing all non-alphanumeric characters.

Then, I create a reversed copy of the cleaned string and compare both strings character by character.

If all characters match, the string is a palindrome.

### Code

```python
class Solution:

    def isPalindrome(self, s: str) -> bool:

        s = "".join(c.lower() for c in s if c.isalnum())

        s1 = s[::-1]

        n = len(s)

        for i in range(n):
            if s[i] != s1return False

        return True
```

### Example

Input:

```python
s = "A man, a plan, a canal: Panama"
```

Cleaned String:

```python
amanaplanacanalpanama
```

Reversed String:

```python
amanaplanacanalpanama
```

Output:

```python
True
```

### Logic

- Remove spaces, special characters, and punctuation.
- Convert all characters to lowercase.
- Create a reversed copy of the cleaned string.
- Compare both strings character by character.
- If any mismatch is found, return `False`.
- Otherwise, return `True`.

### Why Do We Use `isalnum()`?

```python
c.isalnum()
```

checks whether a character is:

- A letter (`a-z`, `A-Z`)
- A digit (`0-9`)

This helps ignore spaces and special characters.

### Why Do We Use `lower()`?

```python
c.lower()
```

converts all characters to lowercase.

Example:

```text
A == a
```

after conversion:

```text
a == a
```

This makes the palindrome check case-insensitive.

### Why Do We Create `s1 = s[::-1]`?

```python
s[::-1]
```

creates a reversed copy of the string.

Example:

```python
"abc" → "cba"
```

We compare the original and reversed strings to determine whether the string reads the same forward and backward.

### Complexity

- **Time Complexity: O(n+n+n)** → Creating the cleaned string, reversing it, and comparing characters all take linear time.
- **Space Complexity: O(n+n)** → Extra space is used for the cleaned string and the reversed string.

### Limitation

This approach uses extra space to store the reversed string.

### Comparison

| Approach | Time Complexity | Space Complexity |
|-----------|----------------|------------------|
| Reverse String Comparison | O(n) | O(n) |
| Two Pointers (Optimal) | O(n) | O(1) |

### Interview Follow-up

**Why is this considered a brute force approach?**

→ An extra reversed string is created and stored in memory before comparison.

**Can we avoid creating the reversed string?**

→ Yes. Using the Two Pointers technique, we can compare characters directly from both ends.

**Why is the Two Pointers approach considered better?**

→ It achieves the same O(n) time complexity while reducing the space complexity from O(n) to O(1).

### Key Learning

Creating a reversed copy of the string is an easy way to check for palindromes, but using Two Pointers is more space-efficient because it avoids storing an additional string.
