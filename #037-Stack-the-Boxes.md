# [Stack the Boxes](https://edabit.com/challenge/fjABkcxPwwmo8r2ux)
Published by [Matt](https://edabit.com/user/BkPgkDQGHm66X4Qai)

algebra algorithms logic math numbers

Some of the cubes are hidden behind other cubes. Model one consists of one cube. Model two consists of four cubes, and so on...
Write a function that takes a number `n` and returns the number of stacked boxes in a model `n` levels high, visible and invisible.

`stackBoxes(1) ➞ 1`

`stackBoxes(2) ➞ 4`

`stackBoxes(0) ➞ 0`

Step `n` is a positive integer.

### Time Complexity:
The function calculates the result with the formula `n * n`, or equivalently `n^2`. This single multiplication operation is an _O(1)_time complexity because it completes in constant time, regardless of the value of `n`.

### Space Complexity:
The space complexity is also _O(1)_because the function only stores a single integer (the result), regardless of the size of `n`.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:zDnMSfsh)