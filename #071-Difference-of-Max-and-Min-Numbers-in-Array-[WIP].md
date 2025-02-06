# [Difference of Max and Min Numbers in Array](https://edabit.com/challenge/vXx97vHQfhv2HjsAq) 
Published by [Helen Yu](https://edabit.com/user/mNMQvcxKSSvqqMYCH) 

arrays loops math numbers

Create a function that takes an array and returns the **difference** between the biggest and smallest numbers.

```
differenceMaxMin([10, 4, 1, 4, -10, -50, 32, 21]) ➞ 82
// Smallest number is -50, biggest is 32.
```

```
differenceMaxMin([44, 32, 86, 19]) ➞ 67
// Smallest number is 19, biggest is 86.
```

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