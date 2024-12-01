# [Compare Strings by Count of Characters](https://edabit.com/challenge/XqRSzmXMuZNrqsLt9)
Published by [Helen Yu](https://edabit.com/user/mNMQvcxKSSvqqMYCH)

conditions strings validation

Create a function that takes two strings as arguments and return either `true` or `false` depending on whether the total number of characters in the first string is equal to the total number of characters in the second string.

`comp("AB", "CD") ➞ true`

`comp("ABC", "DE") ➞ false`

`comp("hello", "edabit") ➞ false`

Don't forget to `return` the result.

### Time Complexity:
The time complexity of this function is _O(1)_. The `std::string::size()` & `std::string::length()` functions retrieves the length of a string in constant time _O(1)_, as the size is stored as a property within the string object.
Comparing two integers is also  _O(1)_. Counting Characters in manual approach: The loop over `str1` iterates through each character in the string. If the length of `str1` is 𝑛, this takes  _O(n)_. Similarly, the loop over `str2` iterates through each character in the string. If the length of `str2` is 
𝑚, this takes  _O(m)_. Comparing two integers (the counts) is _O(1)_.

### Space Complexity:
The time complexity of this function is _O(1)_. The function does not allocate any additional memory beyond the input strings. The size comparison is performed using existing properties of the strings.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:m6qlTd2M)