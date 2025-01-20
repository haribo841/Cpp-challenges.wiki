# [Case Insensitive Comparison](https://edabit.com/challenge/ZbhnvGYsHRuXA4kkY) 
Published by [Matt](https://edabit.com/user/BkPgkDQGHm66X4Qai) 

language_fundamentals strings validation

Write a function that validates whether two strings are identical. Make it case insensitive.

`match("hello", "hELLo") ➞ true`

`match("motive", "emotive") ➞ false`

`match("venom", "VENOM") ➞ true`

`match("mask", "mAskinG") ➞ false`

---

### Time Complexity:

Approach 1

**1. Conversion to Lowercase:**
* The `std::transform` function iterates through each character of the string, taking _O(n₁)_ for `str1` and _O(n₂)_ or `str2`, where 𝑛₁ and 𝑛₂ are the lengths of `str1` and `str2` respectively.

**2. Comparison:**
* Comparing the two strings takes _O(min(n₁, n₂))_, as the comparison halts as soon as a mismatch is found.

Approach 2

* The `std::tolower` function operates in _O(1)_ for each character.
* The `std::equal`  function compares up to the smaller length of the two strings, so the worst-case time complexity is _O(min(n₁, n₂))_, where 𝑛₁ and 𝑛₂ are the lengths of `str1` and `str2`.

### Space Complexity:

* The `std::transform` function modifies the strings in place, so no extra space is allocated.
* Constant space is used apart from input strings.
* No additional storage is required; characters are compared directly during traversal.

---

Approach 1
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:SS9O2dEo)

Approach 2
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:cZESHumd)