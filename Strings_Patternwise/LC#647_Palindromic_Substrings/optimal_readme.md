# LeetCode 647: Palindromic Substrings

## Optimal Approach: Expand Around Center

In this approach, I treat every character as the center of a palindrome and expand outward to count all possible palindromic substrings.

For every index:

- Count odd-length palindromes using the current character as the center.
- Count even-length palindromes using the gap between two characters as the center.
- Expand as long as the characters on both sides match.
- Every successful expansion represents one palindrome.

### Code

```python
class Solution:

    def countSubstrings(self, s: str) -> int:

        n = len(s)
        result = 0

        for i in range(n):

            result += self.expand(s, i, i)       # Odd length palindromes
            result += self.expand(s, i, i + 1)   # Even length palindromes

        return result

    def expand(self, s, left, right):

        result = 0

        while left >= 0 and right < len(s) and s[left] == s[right]:

            result += 1

            left -= 1
            right += 1

        return result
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

Total Count:

```text
6
```

### Logic

For every index `i`:

#### Odd-Length Palindromes

```python
self.expand(s, i, i)
```

Examples:

```text
a
aba
abcba
```

The center is a single character.

---

#### Even-Length Palindromes

```python
self.expand(s, i, i + 1)
```

Examples:

```text
aa
abba
abccba
```

The center lies between two characters.

---

The `expand()` function keeps moving outward:

```python
left -= 1
right += 1
```

As long as:

```python
s[left] == s[right]
```

Every successful expansion contributes one palindrome.

### Why Do We Need Both Odd and Even Centers?

Consider:

```text
aba
```

Center:

```text
 b
```

Odd-length palindrome.

---

Consider:

```text
abba
```

Center:

```text
bb
```

Even-length palindrome.

---

If we only checked:

```python
expand(s, i, i)
```

we would miss all even-length palindromes.

Therefore both checks are necessary.

### What Does `self.expand()` Mean?

```python
self.expand(s, i, i)
```

Here:

```python
expand()
```

is another method inside the same class.

The keyword:

```python
self
```

refers to the current object of the class.

Example:

```python
obj = Solution()
```

When Python executes:

```python
self.expand(...)
```

it internally calls:

```python
obj.expand(...)
```

Using `self` allows one method of the class to call another method of the same class.

### Dry Run

Input:

```python
s = "aba"
```

For:

```python
i = 1
```

Call:

```python
expand(s, 1, 1)
```

Expansion:

```text
b
aba
```

Count:

```text
2
```

For all indices:

```text
a
b
a
aba
```

Total:

```text
4
```

### Time Complexity

#### Expansion Cost

For every center, expansion can move outward up to:

```text
O(n)
```

characters.

#### Number of Centers

For a string of length `n`:

```text
n odd centers
n even centers
```

Total centers:

```text
2n
```

#### Overall Time Complexity

```text
O(2n × n)
```

```text
O(2n²)
```

Ignoring constants:

```text
O(n²)
```

### Space Complexity

```text
O(1)
```

No extra arrays, strings, sets, or hash maps are used.

Only a few variables are maintained:

```python
left
right
result
i
```

### Comparison

| Approach | Time Complexity | Space Complexity |
|-----------|----------------|------------------|
| Generate All Substrings + Check Palindrome | O(n³) | O(1) |
| Expand Around Center (Optimal) | O(n²) | O(1) |

### Improvement Over Brute Force

- No need to generate every possible substring.
- No repeated palindrome checks on the same substring.
- Reduces the time complexity from **O(n³)** to **O(n²)**.
- Uses constant extra space.

### Interview Follow-up

**Why do we call `expand(s, i, i)`?**

→ To count all odd-length palindromes centered at index `i`.

**Why do we call `expand(s, i, i + 1)`?**

→ To count all even-length palindromes centered between two characters.

**Why does `result += 1` happen inside the while loop?**

→ Every successful expansion forms a valid palindrome.

**Why do we use `self.expand()`?**

→ `expand()` is another method inside the same class, so `self` is used to access it.

### Key Learning

Many palindrome problems become en solved using the **Expand Around Center** technique. Instead of generating all substrings, we directly grow palindromes from their centers, reducing the complexity from **O(n³)** to **O(n²)** while keeping **O(1)** extra space.
