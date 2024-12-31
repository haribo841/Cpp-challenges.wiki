# [Max Min Difference](https://edabit.com/challenge/mFJKAPqMic4hGqjE7)
Published by [NoisNette](https://edabit.com/user/eMuCpJ2spXWkJjWNz)

arrays math numbers

Given an array of integers, return the _difference_ between the largest and smallest integers in the array.

```
difference([10, 15, 20, 2, 10, 6]) ➞ 18
# 20 - 2 = 18
```

```
difference([-3, 4, -9, -1, -2, 15]) ➞ 24
# 15 - (-9) = 24
```

`difference([4, 17, 12, 2, 10, 2]) ➞ 15`

### Time Complexity:
The time complexity is _O(n)_. Finding max and min values: The function iterates over the array once, performing constant-time comparisons for each element. For an array of size 𝑛, this takes _O(n)_.

### Space Complexity:
The time complexity is _O(1)_. The function uses a constant amount of extra space for `max_val` and `min_val`. No additional memory is allocated that depends on the input size.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:wTHsC2v0)