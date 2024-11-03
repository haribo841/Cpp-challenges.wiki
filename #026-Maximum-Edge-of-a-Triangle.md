# [Maximum Edge of a Triangle](https://edabit.com/challenge/56XXwAkLJGbEccYfn)
Published by [Matt](https://edabit.com/user/BkPgkDQGHm66X4Qai)

algorithms math numbers

Create a function that finds the maximum range of a triangle's third edge, where the side lengths are all integers.

`nextEdge(8, 10) ➞ 17`

`nextEdge(5, 7) ➞ 11`

`nextEdge(9, 2) ➞ 10`

**READ EVERY WORD CAREFULLY, CHARACTER BY CHARACTER!**

`(side1 + side2) - 1` = maximum range of third edge.

The side lengths of the triangle are positive integers.

Don't forget to `return` the result.

### Time Complexity:
The time complexity of `nextEdge` is _O(1)_, or constant time. The function performs a single addition and a subtraction, both of which are constant-time operations, independent of the values of `side1` and `side2`.

### Space Complexity:
The space complexity is also _O(1)_. The function requires space for the integer inputs `side1` and `side2` and the integer result, all of which use a constant amount of memory.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:RFFJ8eZr)