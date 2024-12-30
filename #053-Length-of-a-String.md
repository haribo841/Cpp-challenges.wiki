# [Recursion: Length of a String](https://edabit.com/challenge/LLghsZNEvYKMXvjzf)
Published by [Matt](https://edabit.com/user/BkPgkDQGHm66X4Qai)

language_fundamentals recursion strings

Write a function that returns the length of a string. **Make your function recursive.**

`length("apple") ➞ 5`

`length("make") ➞ 4`

`length("a") ➞ 1`

`length("") ➞ 0`

### Time Complexity:
Approach 1: _O(n²)_
* `str.empty()`: This operation checks whether the string is empty, and it has a constant time complexity, _O(1)_.
* `str.substr(1)`: This operation creates a new string by copying all characters of the input string except the first one. The cost of this operation is proportional to the length of the substring being created. For a string of length 𝑛, this takes _O(n)_.
* The function is called recursively 𝑛 times (once for each character in the string until it becomes empty).
* Each recursive call involves _O(n)_ work for creating the substring.
* Thus, the overall time complexity is the sum of the costs of all recursive calls:
_O(n)_+_O(n-1)_+_O(n-2)_+...+_O(1)_=_O(n²)_

If we could use `const char*` instead of `std::string`: _O(n)_
* Each recursive call processes one character of the string.
* If the string has 𝑛 characters, there are 𝑛 recursive calls (one for each character, plus a final call for the null terminator).

### Space Complexity:
Approach 1: _O(n²)_
* In each recursive call, a new substring is created using `str.substr(1)`.
* For a string of length 𝑛:
  * The first call creates a substring of length 𝑛-1.
  * The second call creates a substring of length 𝑛-2, and so on.
* Each substring requires memory proportional to its length.
* The total memory used for all substrings is:
_O(n)_+_O(n-1)_+_O(n-2)_+...+_O(1)_=_O(n²)_

If we could use `const char*` instead of `std::string`: _O(n)_
* The function uses a recursive approach, which means each call adds a frame to the call stack.
* For a string of length 𝑛, there are 𝑛+1 recursive calls (one for each character and one for the base case).
* The stack frames occupy _O(n)_ space, as there are 𝑛 active frames at the deepest point of recursion.

Approach 1:
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:KCMWbWhT)
Approach 2:
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:I8d9NJAa)