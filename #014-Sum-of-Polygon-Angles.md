# [Sum of Polygon Angles](https://edabit.com/challenge/MjqfxLg3pNv4enF9f)
Published by [Mubashir Hassan](https://edabit.com/user/T6iBEE2jp7f7iEF2P)

functional_programming math numbers

Given an n-sided regular polygon `n`, return the total **sum of internal angles** (in degrees).

`sumPolygon(3) ➞ 180`

`sumPolygon(4) ➞ 360`

`sumPolygon(6) ➞ 720`

`n` will always be greater than 2.

The formula **(n - 2) x 180** gives the sum of all the measures of the angles of an **n-sided** polygon.

### Time Complexity:
The time complexity of the `sumPolygon` function is  _O(1)_.
This involves a single subtraction and multiplication operation, both of which are constant-time operations. Thus, the time complexity is _O(1)_, independent of 𝑛.

### Space Complexity:
The space complexity is also _O(1)_. The function only needs to store the input value 𝑛 and the result of the calculation, both of which require constant space.

![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:LPp0gNHw)