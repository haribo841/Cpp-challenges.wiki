# [Both Zero, Negative or Positive](https://edabit.com/challenge/8BnYMTRgHwBk75HPG)
Published by [Robotics and coding](https://edabit.com/user/vyjsccgf4QX5xmiuB)

conditions math numbers validation

Write a function that returns `true` if both numbers are:
* Smaller than `0`, OR ...
* Greater than `0`, OR ...
* Exactly `0`

Otherwise, return `false`.

`both(6, 2) ➞ true`

`both(0, 0) ➞ true`

`both(-1, 2) ➞ false`

`both(0, 2) ➞ false`

Inputs will always be two numbers.

### Time Complexity:
The time complexity is _O(1)_. The function performs a constant number of comparisons (`<`, `>` and `==`), regardless of the input values.
The condition essentially checks if both numbers have the same **sign** or are both **zero**. The product of two numbers is positive if and only if both numbers have the same sign (positive or negative), so we can compress it further into a single condition.

### Space Complexity:
The space complexity is _O(1)_. The function uses a fixed amount of space for variables and does not allocate any additional memory.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:jCtTUBEK)