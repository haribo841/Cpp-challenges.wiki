# [Is the String Empty?](https://edabit.com/challenge/MF97Xr4QJJmNLtDhy)
Published by [Helen Yu](https://edabit.com/user/mNMQvcxKSSvqqMYCH)

language_fundamentals strings validation

Create a function that returns `true` if a string is empty and `false` otherwise.

`isEmpty("") ➞ true`

`isEmpty(" ") ➞ false`

`isEmpty("a") ➞ false`

A string containing only whitespaces `" "` does **not** count as empty.

Don't forget to `return` the result.

### Time Complexity:
The time complexity of this function is _O(1)_. The `std::string::empty()` function checks whether the string's size is 0. This is implemented in constant time because `std::string` internally keeps track of its size.

### Space Complexity:
The time complexity of this function is _O(1)_. The function uses no additional memory except for the string input, which is passed by value or reference (depending on usage). Internally, no extra memory is allocated for the check.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:f12BgtyL)