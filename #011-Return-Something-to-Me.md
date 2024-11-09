# [Return Something to Me!](https://edabit.com/challenge/gDyxBf28LeK6Krq5G)
Published by [Caleb Miller‮](https://edabit.com/user/2QziknsznNeMPRh3g)

language_fundamentals strings

Write a function that returns the string "something" joined with a space " " and the given argument a.

`giveMeSomething("is better than nothing") ➞ "something is better than nothing"`

`giveMeSomething("Bob Jane") ➞ "something Bob Jane"`

`giveMeSomething("something") ➞ "something something"`

Assume an input is given.

### Time Complexity:
_O(𝑛 )_, where 𝑛 is the length of the input string a.

The function concatenates two strings: a constant string "something " and the input string a.

The time complexity of concatenating two strings of lengths 𝑚 and 𝑛 is 𝑂(𝑚+𝑛).
In this case, since "something " is a constant string of length 10, the time complexity simplifies to 𝑂(𝑚+𝑛), where 𝑛 is the length of the input string a.

### Space Complexity:
_O(𝑛 )_, where 𝑛 is the length of the input string a.

The function creates a new string that is the concatenation of "something " and the input string a.

The new string's length is 10+𝑛, which is proportional to the length of the input string a.

![flowchart](https://diagrams.helpful.dev/d/d:kbrTAlaT)

Concatenation using the `+` operator in simple cases is optimized by the compiler and can use allocated memory more efficiently, but in this case `append` was faster, perhaps because it is in a situation where the target string already has allocated memory, since it minimizes memory allocation operations. `stringstream` was the slowest, so it is better to avoid it in critical sections that require high performance.
