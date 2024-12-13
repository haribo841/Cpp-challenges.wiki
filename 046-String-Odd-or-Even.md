# [Is the String Odd or Even?](https://edabit.com/challenge/fD8ngvn5ny8SEdXin)
Published by [Mubashir Hassan](https://edabit.com/user/T6iBEE2jp7f7iEF2P)

conditions strings validation

Given a string, return `true` if its length is even or `false` if the length is odd.

```
oddOrEven("apples") ➞ true
// The word "apples" has 6 characters.
// 6 is an even number, so the program outputs true.
```

```
oddOrEven("pears") ➞ false
// "pears" has 5 letters, and 5 is odd.
// Therefore the program outputs false.
```

`oddOrEven("cherry") ➞ true`

### Time Complexity:
1. **String Length Calculation:**
* The `size()` method of a `std::string` is typically _O(1)_ because the length of the string is stored as a member variable in most implementations of `std::string`. Accessing this length does not require iterating over the string.
2. **Modulo Operation:**
* Calculating `𝑠.𝑠𝑖𝑧𝑒()%2` is an arithmetic operation and takes _O(1)_.
3. **Return Statement:**
* The function returns the result of a boolean expression, which is also _O(1)_.

In **Manual Counting** approach:
* The `for` loop iterates through each character in the string. If the length of the string is 𝑛, this operation takes _O(n)_.

### Space Complexity:
The time complexity of this function is _O(1)_.
1. **Auxiliary Space:**
* The function does not allocate any additional memory. It operates on the input string and returns a boolean value.
2. **Input String:**
* The function does not make any copies of the string or require extra storage.

![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:1jrUAZXF)
Manual approach:
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:BMEJjAPq)