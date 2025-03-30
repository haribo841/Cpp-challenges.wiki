# [Area of a Triangle](https://edabit.com/challenge/HvYiBXgfPtnDHitym)
Published by [Helen Yu](https://edabit.com/user/mNMQvcxKSSvqqMYCH)

geometry math numbers

Write a function that takes the base and height of a triangle and `return` its area.

`triArea(3, 2) ➞ 3`

`triArea(7, 4) ➞ 14`

`triArea(10, 10) ➞ 50`

Notes

* The area of a triangle is: `(base * height) / 2`

* Don't forget to return the result.


### Time Complexity
_O(1)_, which is constant time complexity.

The function performs a few basic arithmetic operations (multiplication and division) and returns the result.
The time taken for this operation does not depend on the size or value of the input; it is constant.

### Space Complexity
_O(1)_, which is constant space complexity.

The function uses a fixed amount of space for the input parameters `base` and `height`, and the return value.
No additional memory is allocated dynamically.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczNnkMuGwY-CZyyoW8e7wkBJYS9GcZyU_cqDRCNTGaor3-BJP1ED0GWuiBOV6-Q24o6AgomZ3aSfkwHnkLFEkYZE8HLd-Z7yZtMSBfACQx2yRy0s8YTDAlz0QoineTq1RtmgpwlT2vZFo_E1I4TnVBqr=w1560-h612-s-no-gm?authuser=4)

The bitwise right shift approach is faster than the arithmetic division for dividing by 2 when inputs are guaranteed to be non-negative. However, remember that bitwise shifts can give incorrect results if the product of base * height is negative, as it doesn't handle rounding in the same way.