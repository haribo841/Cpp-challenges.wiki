# [Is the Number Even or Odd?](https://edabit.com/challenge/65dsmYkHsenAJ3979)
Published by [Alex Golubov](https://edabit.com/user/2fczN3Aos7Gunvg4k)

conditions math numbers validation

Create a function that takes a number as an argument and returns `"even"` for even numbers and `"odd"` for odd numbers.

`isEvenOrOdd(3) ➞ "odd"`

`isEvenOrOdd(146) ➞ "even"`

`isEvenOrOdd(19) ➞ "odd"`

Dont forget to `return` the result.

Input will always be a valid integer.

Expect negative integers (whole numbers).

Tests are case sensitive (return `"even"` or `"odd"` in lowercase).

### Time Complexity:
The time complexity of this function is _O(1)_. The `%` operator computes the remainder when dividing by 2, _O(1)_. The ternary operator evaluates a condition and returns one of two strings. The evaluation and selection are constant-time operations, _O(1)_.

### Space Complexity:
The time complexity of this function is _O(1)_. No additional memory is used apart from the return string, which is fixed in size ("even" or "odd").
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:QTXq8uxQ)