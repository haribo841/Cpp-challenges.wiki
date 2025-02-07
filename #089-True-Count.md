# [How Much is True?](https://edabit.com/challenge/L2vdn63Hwe7geoZQj)
Published by [Sneaky Snek](https://edabit.com/user/iENWitxXThu9wWhwz)

arrays language_fundamentals

Create a function which returns the number of `true` values there are in an array.

`countTrue({true, false, false, true, false}) ➞ 2`

`countTrue({false, false, false, false}) ➞ 0`

`countTrue({}) ➞ 0`

Return `0` if given an empty array.

All array items are of the type bool (`true` or `false`).

### Time Complexity:
The time complexity of `flipIntBool` is _O(1)_, or constant time. The function performs a single subtraction operation (or XOR), which completes in constant time regardless of the input value.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires space for the input parameter (`ib`) and the return value (an integer). There is no additional memory allocation that scales with the input size.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:8Sx3rvu0)