# [Profitable Gamble](https://edabit.com/challenge/KWHHhfYMDEEvASK6G)
Published by [Helen Yu](https://edabit.com/user/mNMQvcxKSSvqqMYCH)

conditions math validation

Create a function that takes three arguments `prob`, `prize`, `pay` and returns `true` if `prob * prize > pay`; otherwise return `false`.

To illustrate:

`profitableGamble(0.2, 50, 9)`

... should yield `true`, since the net profit is 1 (0.2 * 50 - 9), and 1 > 0.

`profitableGamble(0.2, 50, 9) ➞ true`

`profitableGamble(0.9, 1, 2) ➞ false`

`profitableGamble(0.9, 3, 2) ➞ true`

FPS stands for "frames per second" and it's the number of frames a computer screen shows every second.

A profitable gamble is a game that yields a positive net profit, where net profit is calculated in the following manner: net_outcome = probability_of_winning * prize - cost_of_playing.

### Time Complexity:
The time complexity of `profitableGamble` is _O(1)_, or constant time, because it performs a fixed number of arithmetic operations and a comparison, none of which depend on the input values of `prob`, `prize`, or `pay`.

### Space Complexity:
The space complexity is also _O(1)_, as it only requires space for the input parameters (`prob`, `prize`, `pay`) and the boolean result, which all occupy a constant amount of memory.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:q1AMeQqA)