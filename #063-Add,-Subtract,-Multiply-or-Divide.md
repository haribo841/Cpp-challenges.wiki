# [Add, Subtract, Multiply or Divide?](https://edabit.com/challenge/xL5xcGcZcZY8srSzz)
Published by [Matt](https://edabit.com/user/BkPgkDQGHm66X4Qai)

math numbers

Write a function that takes two numbers and returns if they should be added, subtracted, multiplied or divided to get 24. If none of the operations can give 24, return `"Invalid"`.

`operation(15, 9) ➞ "added"`

`operation(26, 2) ➞ "subtracted"`

`operation(11, 11) ➞ "Invalid"`

Only integers are used as test input.

Numbers should be added, subtracted, divided or multiplied in the order they appear in the parameters.

The function should return either `"added"`, `"subtracted"`, `"divided"`, `"multiplied"` or `"Invalid"`.

### Time Complexity:
The time complexity is _O(1)_. Each operation (addition, subtraction, multiplication, division) is _O(1)_. The function performs a constant number of operations (4 comparisons, at most). Using a `switch` statement for this problem is not straightforward because the conditions involve comparisons, and `switch` in C++ only supports constant expressions or values (e.g., integers, characters). Precalculating values to use switch and/or enum and especially map (either unordered or ordered, but that second one would be overkill) would be slower than just if-elses.

### Space Complexity:
The space complexity is _O(1)_. The function uses a fixed amount of memory for inputs and the return value. No additional memory is allocated.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:9zNDcz1s)