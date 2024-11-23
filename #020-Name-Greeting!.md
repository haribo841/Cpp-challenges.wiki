# [Find the Perimeter of a Rectangle](https://edabit.com/challenge/MtG39AgXhyeePSiY2)
Published by [Matt](https://edabit.com/user/BkPgkDQGHm66X4Qai)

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

As challenge #011 used Concatenation, I wanted to use different approach `std::string::append`, which is almost twice faster since it directly modifies the string without creating temporary objects or additional overhead.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:T3ZOkOgd)

My own implementation of append was lambda function which adds additional function call overhead and may prevent certain compiler optimizations so it was slowest among all methods.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:2HqEJDoC)

Another approach to make non-lambda append. Faster than the lambda-based implementation, but still slower than both `append` and `concatenate`:
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:LIFt5pgE)