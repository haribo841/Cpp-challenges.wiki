# [Basic Variable Assignment](https://edabit.com/challenge/F7KH5DHbst7p8f4GW)
Published by [Mubashir Hassan](https://edabit.com/user/T6iBEE2jp7f7iEF2P)

bugs functional_programming language_fundamentals strings

A student learning C++ was trying to make a function. His code should concatenate a passed string `name` with string `"Edabit"` and store it in a variable called `result`. He needs your help to fix this code.

`nameString("Mubashir") ➞ "MubashirEdabit"`

`nameString("Matt") ➞ "MattEdabit"`

`nameString("C++") ➞ "C++Edabit"`

Don't forget to return the result.

### Time Complexity:
The time complexity of this function is _O(n)_, where 𝑛 is the length of the `name` string. This is because the concatenation operation (`name + b`) involves copying all characters in both `name` and `b` into a new string, which takes time proportional to the combined length of the strings.

### Space Complexity:
The space complexity is also _O(n)_, as the function creates a new string `result` with a length equal to the combined length of `name` and `"Edabit"`. This requires additional memory proportional to 𝑛.

![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:g2W7MfVz)