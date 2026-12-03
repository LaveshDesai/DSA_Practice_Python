# LeetCode 125: Valid Palindrome

## Optimal Approach: Two Pointers (O(1) Extra Space)

In this approach, I use two pointers directly on the original string.

- One pointer starts from the beginning.
- The other pointer starts from the end.
- Skip all non-alphanumeric characters.
- Compare the remaining characters after converting them to lowercase.
- If a mismatch is found, the string is not a palindrome.

This approach avoids creating a new string and is therefore more space-efficient.

### Code

```python
class Solution:

    def isPalindrome(self, s: str) -> bool:

        i, j = 0, len(s) - 1

        while i < j:

            while i < j and not s[i].isalnum():
                i += 1

            while i < j and not s[j].isalnum():
                j -= 1

            if s[i].lower() != s[j].lower():
                return False

            i += 1
            j -= 1

        return True
```

### Example

Input:

```python
s = "A man, a plan, a canal: Panama"
```

Output:

```python
True
```

### Logic

- Start with two pointers at both ends of the string.
- Skip any character that is not a letter or digit.
- Convert characters to lowercase before comparing.
- If both characters match, move the pointers inward.
- If a mismatch is found, return `False`.
- If the entire string is checked successfully, return `True`.

### Why Do We Use `isalnum()`?

```python
s[i].isalnum()
```

checks whether the character is:

- A letter (`a-z`, `A-Z`)
- A digit (`0-9`)

This allows us to ignore spaces and special characters.

### Why Do We Use `lower()`?

```python
s[i].lower()
```

This makes the comparison case-insensitive.

Example:

```text
'A' and 'a'
```

become:

```text
'a' and 'a'
```

### Why Is This Better Than Creating a New String?

Previous approach:

```python
s = "".join(c.lower() for c in s if c.isalnum())
```

creates a new string of length `n`.

This approach:

```python
i, j = 0, len(s) - 1
```

works directly on the original string and avoids storing a cleaned copy.

### Complexity

#### Time Complexity

- **O(n)** → Every character is visited at most once by either pointer.

#### Space Complexity

- **O(1)** → Only two pointers (`i` and `j`) are used.

### Comparison

| Approach | Time Complexity | Space Complexity |
|-----------|----------------|------------------|
| Reverse String Comparison | O(n) | O(n) |
| Clean String + Two Pointers | O(n) | O(n) |
| Direct Two Pointers (Optimal) | O(n) | O(1) |

### Improvement Over Previous Approach

- No cleaned string is created.
- No reversed string is created.
- Uses constant extra space.
- Maintains the same O(n) time complexity.

### Interview Follow-up

**Why do we skip non-alphanumeric characters?**

→ The problem states that only letters and digits should be considered during palindrome checking.

**Why do we move both pointers after a successful comparison?**

→ The current pair of characters has already been verified, so we continue checking the remaining characters.

**Why is this considered the optimal solution?**

→ It achieves O(n) time and O(1) extra space while directly processing the original string.

### Key Learning

When checking for a palindrome, using two pointers from both ends is often the most efficient approach because it avoids creating additional strings and works in constant extra space.
