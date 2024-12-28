# [Is the Last Character an "N"?](https://edabit.com/challenge/X6bdx2N7rHorgHXe4)
Published by [Matteo Matt](https://edabit.com/user/5ob62R4M4Ris4Yweg)

conditions regex strings validation

Create a function that takes a string (a random name). If the last character of the name is an "n", return `true`, otherwise return `false`.

`isLastCharacterN("Aiden") ➞ true`

`isLastCharacterN("Piet") ➞ false`

`isLastCharacterN("Bert") ➞ false`

`isLastCharacterN("Dean") ➞ true`

The last character is always lowercase. The function must return a boolean value ( i.e. `true` or `false`).

### Time Complexity:
The `word.length()` function computes the length of the string in _O(1)_, as the length is stored internally in the `std::string` class.
Accessing the character at position `word.length() - 1` is done in _O(1)_. Comparing the character to `'n'` is a constant time operation, _O(1)_.
The `.back()` method accesses the last character in constant time, _O(1)_ (**x5 slower**).

### Space Complexity:
The time complexity of this function is _O(1)_. The function does not use any additional memory beyond a constant amount for the comparison.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:l6P7FNPA)