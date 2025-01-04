# [Check String for Spaces](https://edabit.com/challenge/pJ2NGzFtsrbbGNfFA)
Published by [Helen Yu](https://edabit.com/user/mNMQvcxKSSvqqMYCH)

strings validation

Create a function that returns `true` if a string contains any spaces.

`hasSpaces("hello") ➞ false`

`hasSpaces("hello, world") ➞ true`

`hasSpaces(" ") ➞ true`

`hasSpaces("") ➞ false`

`hasSpaces(",./!@#") ➞ false`

An empty string does not contain any spaces.

Try doing this without RegEx.

### Time Complexity:
The time complexity is _O(n)_. The function iterates over each character in the string exactly once. For a string of length 
𝑛, it performs _O(n)_ character checks in the worst case (when there are no spaces).

### Space Complexity:
The space complexity is _O(1)_. The function uses a fixed amount of additional space for variables (`char c` and loop control). No extra memory is allocated for processing.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:cL0AXda5)