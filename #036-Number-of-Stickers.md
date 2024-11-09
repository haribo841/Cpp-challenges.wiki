# [Number of Stickers](https://edabit.com/challenge/2STCnKx6TBEkGJiXe)
Published by [Mubashir Hassan](https://edabit.com/user/T6iBEE2jp7f7iEF2P)

algebra math

Given a Rubik's Cube with a side length of `n`, return the number of individual stickers that are needed to cover the whole cube.

* The Rubik's cube of side length `1` has **6 stickers**.
* The Rubik's cube of side length `2` has **24 stickers**.
* The Rubik's cube of side length `3` has **54 stickers**.

`howManyStickers(1) ➞ 6`

`howManyStickers(2) ➞ 24`

`howManyStickers(3) ➞ 54`

Keep in mind there are 6 faces to keep track of.

Expect only positive whole numbers.

### Time Complexity:
The time complexity of `howManyStickers` is _O(1)_, or constant time, because it only performs a few basic arithmetic operations that do not depend on the value of _n_ in terms of iteration or recursion.

### Space Complexity:
The space complexity is also _O(1)_, as it only uses a fixed amount of memory to store the input parameter _n_ and the result.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:ShMzPP36)