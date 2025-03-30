# [Return the Remainder from Two Numbers](https://edabit.com/challenge/bTrM8t39vjrAtYytA)
Published by [Helen Yu](https://edabit.com/user/mNMQvcxKSSvqqMYCH)

math numbers

There is a single operator in C++, capable of providing the remainder of a division operation. Two numbers are passed as parameters. The first parameter divided by the second parameter will have a remainder, possibly zero. Return that value.

`remainder(1, 3) ➞ 1`

`remainder(3, 4) ➞ 3`

`remainder(-9, 45) ➞ -9`

`remainder(5, 5) ➞ 0`

Notes
* The tests only use positive and negative integers.
* Don't forget to return the result.

### Time Complexity
_O(1)_, which is constant time complexity.

The modulus operation is a simple arithmetic operation that computes the remainder of `x` divided by `y`.
The time taken for this operation does not depend on the size or value of the input; it is constant.

### Space Complexity
_O(1)_, which is constant space complexity.

The function uses a fixed amount of space for the input parameters `x` and `x`, and the return value.
No additional memory is allocated dynamically.

![flowchart](https://diagrams.helpful.dev/d/d:1ixDlXID)