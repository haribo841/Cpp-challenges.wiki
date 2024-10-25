# [Find the Perimeter of a Rectangle](https://edabit.com/challenge/yCs49ppiH3WwsaxBe)
Published by [Alon](https://edabit.com/user/Q69qbJ2JtmQFkMXqz)

formatting language_fundamentals strings

Create a function that takes a name and returns a greeting in the form of a string.

`helloName("Gerald") ➞ "Hello Gerald!"`

`helloName("Tiffany") ➞ "Hello Tiffany!"`

`helloName("Ed") ➞ "Hello Ed!"`

The input is always a name (as string).

Don't forget the exclamation mark!

### Time Complexity:
The time complexity of `helloName` is _O(n)_, , where 𝑛 is the length of the input string `name`. This is because concatenating strings involves copying characters from `name`, `"Hello "`, and `"!"` into a new string, which takes time proportional to the combined length of these strings. Thus, the complexity is primarily driven by the length of `name`.

### Space Complexity:
The space complexity is also _O(n)_, as a new string is created to hold the concatenated result. This new string requires space proportional to the length of the input `name`, as well as the fixed characters `"Hello "` and `"!"`.

![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:65gHUBci)