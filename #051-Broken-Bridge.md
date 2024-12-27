# [Broken Bridge](https://edabit.com/challenge/udrQ2ckXP9cXNXiSk)
Published by [corelif](https://edabit.com/user/PWJq8oJNMEhwRGD4M)

language_fundamentals strings validation

Create a function which validates whether a bridge is safe to walk on (i.e. has no gaps in it to fall through).

`isSafeBridge("####") ➞ true`

`isSafeBridge("## ####") ➞ false`

`isSafeBridge("#") ➞ true`

You can expect the bridge's ends connecting it to its surrounding.

### Time Complexity:
The time complexity of this function is _O(n)_. The function iterates through each character in the string exactly once to check for spaces. If the string has 𝑛 characters, the loop takes _O(n)_.

### Space Complexity:
The time complexity of this function is _O(1)_. No additional memory is allocated; the function uses a single loop variable. The input string is not copied or modified.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:PTu6LKpI)