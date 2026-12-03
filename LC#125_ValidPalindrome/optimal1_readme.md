# LeetCode 125: Valid Palindrome

## Optimal Approach: Two Pointers

In this approach, I first create a cleaned string by:

- Converting all characters to lowercase.
- Removing all non-alphanumeric characters.

Then, I use two pointers:

- One pointer starts from the beginning of the string.
- The other pointer starts from the end of the string.

If the characters at both pointers are equal, both pointers move towards the center. If a mismatch is found, the string is not a palindrome.

### Code

```python
class Solution:

    def isPalindrome(self, s: str) -> bool:

        s = "".join(c.lower() for c in s if c.isalnum())

        i, j = 0, len(s) - 1

        while i < j:

            if s[i] != s[j]:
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

Cleaned String:

```text
amanaplanacanalpanama
```

Output:

```python
True
```

### Logic

- Remove all spaces and special characters.
- Convert all characters to lowercase.
- Compare characters from both ends of the string.
- If all characters match, the string is a palindrome.
- If any mismatch is found, return `False`.

### Why Do We Use `isalnum()`?

```python
c.isalnum()
```

checks whether the character is:

- A letter (`a-z`, `A-Z`)
- A digit (`0-9`)

This allows us to ignore spaces and special characters.

### Why Do We Use `lower()`?

```python
c.lower()
```

This converts all characters to lowercase, making the comparison case-insensitive.

Example:

```text
A == a
```

becomes:

```text
a == a
```

### Why Does the Two Pointers Approach Work?

A palindrome reads the same from left to right and right to left.

By comparing characters from both ends simultaneously, we can verify the palindrome property without creating a reversed string.

### Complexity

#### Time Complexity

```text
O(n) + O(n/2)
```

- `O(n)` to create the cleaned string.
- `O(n/2)` to compare characters using two pointers.

Overall:

```text
O(n) + O(n/
