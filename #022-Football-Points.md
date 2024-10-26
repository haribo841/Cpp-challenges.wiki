# [Football Points](https://edabit.com/challenge/XEx3AmFm8rnS3eoJ9)
Published by [christos Merinopoulos](https://edabit.com/user/CBwziWoAPy7qfE5MM)

algebra math numbers

Create a function that takes the number of `wins`, `draws` and `losses` and calculates the number of points a football team has obtained so far.
* `wins` get 3 points
* `draws` get 1 point
* `losses` get 0 points

`footballPoints(3, 4, 2) ➞ 13`

`footballPoints(5, 0, 2) ➞ 15`

`footballPoints(0, 0, 1) ➞ 0`

Inputs will be numbers greater than or equal to `0`.

### Time Complexity:
The time complexity of `footballPoints` is _O(1)_, or constant time. This is because the function performs a fixed number of operations (multiplications and additions), independent of the values of `wins`, `draws`, and `losses`.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires space for the input integers `wins`, `draws`, `losses`, and the integer result, all of which use a constant amount of memory.

![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:isY4M797)