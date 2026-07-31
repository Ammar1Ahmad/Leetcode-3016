# Leetcode-3016
Optimized greedy solution for LeetCode 3016 - Minimum Number of Pushes to Type Word II using frequency sorting to minimize total keypad presses. Time Complexity: O(n).
# 3016. Minimum Number of Pushes to Type Word II

![LeetCode](https://img.shields.io/badge/LeetCode-3016-orange?style=for-the-badge&logo=leetcode)
![Python](https://img.shields.io/badge/Python-3-blue?style=for-the-badge&logo=python)
![Difficulty](https://img.shields.io/badge/Difficulty-Medium-yellow?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Solved-success?style=for-the-badge)

---

## Problem Statement

A telephone keypad contains **8 usable keys (2–9)**, and each key can be assigned any number of lowercase English letters.

Each letter assigned to a key requires:

- First letter → **1 push**
- Second letter → **2 pushes**
- Third letter → **3 pushes**
- ...

The keypad can be **remapped optimally**, with every lowercase letter assigned to exactly one key.

Given a string `word`, determine the **minimum number of key presses** required to type it.

---

## Example

### Example 1

```text
Input:
word = "abcde"

Output:
5
```

Explanation

```
Each letter is placed as the first letter on a different key.

Total pushes = 5
```

---

### Example 2

```text
Input:
word = "xyzxyzxyzxyz"

Output:
12
```

---

### Example 3

```text
Input:
word = "aabbccddeeffgghhiiiiii"

Output:
24
```

---

## Approach

Since every key has exactly one **first position**, one **second position**, and so on:

- There are **8 letters** that can cost **1 push**
- Next **8 letters** cost **2 pushes**
- Next **8 letters** cost **3 pushes**
- ...

To minimize total pushes:

1. Count the frequency of every character.
2. Sort frequencies in descending order.
3. Assign the highest frequencies to the cheapest available positions.
4. Compute the total cost.

This greedy assignment always produces the minimum answer.

---

## Algorithm

1. Count frequency of every character.
2. Sort frequencies in decreasing order.
3. For every frequency:

   - index `0-7` → cost = `1`
   - index `8-15` → cost = `2`
   - index `16-23` → cost = `3`
   - index `24-25` → cost = `4`

4. Return the accumulated cost.

---

## Correctness Proof

Let:

- `f₁ ≥ f₂ ≥ ... ≥ fₖ` be character frequencies.
- `c₁ ≤ c₂ ≤ ... ≤ cₖ` be available push costs.

Suppose a higher frequency character is assigned a larger cost while a lower frequency character receives a smaller cost.

Swapping them changes the total cost by

```
(f_high × c_low + f_low × c_high)
-
(f_high × c_high + f_low × c_low)

=
(f_high - f_low)(c_low - c_high)
≤ 0
```

Thus swapping never increases the answer and usually decreases it.

Therefore assigning the largest frequencies to the smallest costs is always optimal.

Hence the greedy algorithm is correct.

---

## Complexity Analysis

### Time Complexity

- Counting frequencies: **O(n)**
- Sorting at most 26 frequencies: **O(26 log 26)** ≈ **O(1)**

Overall:

```
O(n)
```

---

### Space Complexity

```
O(26)
```

Constant extra space.

---

## Python Solution

```python
class Solution:
    # Same as 3014. Minimum Number of Pushes to Type Word I
    def minimumPushes(self, word: str) -> int:
        freqs = sorted(collections.Counter(word).values(), reverse=True)
        return sum(freq * (i // 8 + 1) for i, freq in enumerate(freqs))
```

---

## Key Insight

The actual keypad layout is irrelevant.

Only the number of available positions for each push count matters:

| Pushes | Available Positions |
|---------|--------------------:|
| 1 | 8 |
| 2 | 8 |
| 3 | 8 |
| 4 | 2 |

Assign the most frequent letters to the cheapest positions.

---

## Tags

- Greedy
- Hash Map
- Sorting
- Frequency Counting
- Simulation

---

## Related Problems

- **LeetCode 3014 — Minimum Number of Pushes to Type Word I**
- Greedy Assignment Problems
- Frequency Sorting

---

## Author

**Ammar Ahmad**

Computer Science Engineer | Cloud & DevOps Enthusiast

If you found this solution helpful, consider ⭐ starring the repository.
