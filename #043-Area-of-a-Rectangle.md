# [Area of a Rectangle](https://edabit.com/challenge/gsWvnP9qysZmQiLCC)
Published by [Mircea Feder](https://edabit.com/user/hH68tRERcMkzpzp7X)

algebra geometry math

Create a function that calculates the area of a rectangle. If the arguments are invalid, your function must return `-1`.

`area(3, 4) ➞ 12`

`area(10, 11) ➞ 110`

`area(-1, 5) ➞ -1`

`area(0, 2) ➞ -1`

### Time Complexity:
The time complexity of this function is _O(1)_. The function checks if `h` and `w` are valid dimensions using the condition `h <= 0 || w <= 0`. These are constant-time checks, taking **O(1)**. Multiplication of two integers `h * w` is also a constant-time operation, taking **O(1)**.

### Space Complexity:
The time complexity of this function is _O(1)_. The function does not allocate any additional memory beyond the input variables `h` and `w`.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:qCjfanaN)