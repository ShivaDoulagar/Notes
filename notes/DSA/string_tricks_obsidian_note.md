# 🔤 String Tricks (DSA + Interviews)

> **Use this note for:** Array & String problems, Sliding Window, Two Pointers, Palindrome checks
> **Language Focus:** Python (interview-friendly)

---

## 🧠 CORE STRING FACTS (VERY IMPORTANT)
- Strings are **immutable** (cannot be changed in-place)
- Any modification → **new string is created**
- Prefer **StringBuilder / list** when frequent changes are needed

---

## 🔍 CHECK CHARACTER TYPES

### ✅ Alphanumeric Check
```python
ch.isalnum()
```
- `True` → letter or digit
- `False` → special character or space

📌 Used in:
- Valid Palindrome
- String cleaning problems

---

### 🔡 Alphabet Check
```python
ch.isalpha()
```

---

### 🔢 Digit Check
```python
ch.isdigit()
```

---

## 🚫 HANDLE SPECIAL CHARACTERS

### ✅ Filter Special Characters
```python
cleaned = ''.join(ch for ch in s if ch.isalnum())
```

### ✅ Get Only Special Characters
```python
specials = [ch for ch in s if not ch.isalnum()]
```

---

## 🔁 STRING ↔ LIST CONVERSION

### String → List of Characters
```python
arr = list(s)
```

### List → String
```python
s = ''.join(arr)
```

📌 Useful for in-place modifications

---

## 🔄 CASE CONVERSION

```python
s.lower()
s.upper()
```

📌 Always normalize case in comparisons

---

## ✂️ SUBSTRING OPERATIONS

```python
s[start:end]   # end is exclusive
```

Example:
```python
s = "abcdef"
s[1:4]  # "bcd"
```

---

## 🔀 STRING REVERSAL

### Using Slicing
```python
rev = s[::-1]
```

### Two Pointer Idea (Interview Logic)
```python
left, right = 0, len(s)-1
while left < right:
    # swap / compare
    left += 1
    right -= 1
```

---

## 🔗 STRING CONCATENATION (IMPORTANT)

### ❌ Avoid in Loops
```python
s += ch   # Slow (O(n))
```

### ✅ Use List + Join
```python
res = []
res.append(ch)
final = ''.join(res)
```

---

## 🧱 STRING BUILDER PATTERN

```python
res = []
for ch in s:
    res.append(ch)
result = ''.join(res)
```

📌 Best for:
- Removing characters
- Rebuilding strings

---

## 🔑 STRING FREQUENCY COUNT

### Using Dictionary
```python
freq = {}
for ch in s:
    freq[ch] = freq.get(ch, 0) + 1
```

### Using Counter
```python
from collections import Counter
freq = Counter(s)
```

📌 Used in:
- Anagrams
- Permutations
- Frequency comparison

---

## 🪟 SLIDING WINDOW STRING TEMPLATE

```python
left = 0
window = set()

for right in range(len(s)):
    while s[right] in window:
        window.remove(s[left])
        left += 1
    window.add(s[right])
```

📌 Used in:
- Longest Substring Without Repeating Characters

---

## 👉 COMMON STRING INTERVIEW PATTERNS

| Pattern | Example Problem |
|------|----------------|
| Two Pointers | Valid Palindrome |
| Sliding Window | Longest Substring |
| Frequency Map | Valid Anagram |
| Build New String | Remove Vowels |

---

## ❌ COMMON MISTAKES
- Using `==` instead of `.equals()` (Java) / `==` vs `is`
- Modifying strings in loops
- Forgetting case normalization
- Resetting sliding window instead of moving left pointer

---

## ✅ CHECKLIST (Before Submitting Code)
- [ ] Case handled?
- [ ] Special characters handled?
- [ ] Pattern identified?
- [ ] Time complexity O(n)?

---

🔥 *Master strings once, reuse logic everywhere.*

