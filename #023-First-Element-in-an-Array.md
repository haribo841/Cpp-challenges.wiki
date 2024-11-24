# [Return the First Element in an Array](https://edabit.com/challenge/c9gEA53X9ND3M6J26)
Published by [iamissam](https://edabit.com/user/yXyKtHG37yBQBzCPP)

arrays language_fundamentals

Create a function that takes a vector containing only numbers and return the first element.

`getFirstValue({1, 2, 3}) ➞ 1`

`getFirstValue({80, 5, 100}) ➞ 80`

`getFirstValue({-500, 0, 50}) ➞ -500`

The first element in an array always has an index of 0.

### Time Complexity:
The time complexity of `getFirstValue` is _O(1)_, or constant time. Accessing an element in a vector by index is a constant-time operation, regardless of the vector's size.

### Space Complexity:
The space complexity is also _O(1)_. The function does not require any additional memory that scales with the size of the input vector. Only the input vector reference and the integer to hold the first element's value are needed, which uses a fixed amount of memory.

![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:k2hembut)
Own implementation
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:C6axTkEv)
Direct check if the vector is empty using pointer logic
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:kdrslzNc)