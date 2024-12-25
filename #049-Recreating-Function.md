# [Recreating the abs() Function](https://edabit.com/challenge/NompZxQLEtYtrT6h5)
Published by [Robotics and coding](https://edabit.com/user/vyjsccgf4QX5xmiuB)

language_fundamentals math numbers

The `abs` function returns the absolute value of a number. This means that it returns a number's positive value. You can think of it as the distance away from zero.

Create a function that recreates this functionality.

`absolute(-5) ➞ 5`

`absolute(-3.14) ➞ 3.14`

`absolute(250) ➞ 250`

Tests will only include valid numbers.

Inverse of #047 challenge.

### Time Complexity:
The time complexity of this function is _O(1)_. The function performs a single comparison 𝑛<0, which takes _O(1)_. Returning 
−𝑛 or 𝑛 is a constant-time operation _O(1)_.

### Space Complexity:
The time complexity of this function is _O(1)_. No additional memory is used apart from the input 𝑛 and the return value.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:siLhO2N8)