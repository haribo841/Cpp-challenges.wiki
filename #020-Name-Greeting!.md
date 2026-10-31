# 020 Name Greeting

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/020%20Name%20Greeting.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/020%20Name%20Greeting.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test20.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a function that takes a name and returns a greeting in the form of a string.
#include <string>
#include <sstream>
#include "020 Name Greeting.h"
std::string helloName(std::string name) {
    // Initial strings
    const char* greetingStart = "Hello ";
    const char* greetingEnd = "!";

    // Calculate lengths
    size_t greetingStartLen = std::strlen(greetingStart);
    size_t nameLen = name.size();
    size_t greetingEndLen = std::strlen(greetingEnd);

    // Total length for the final string, including null terminator
    size_t totalLength = greetingStartLen + nameLen + greetingEndLen;

    // Allocate buffer for the concatenated result
    char* buffer = new char[totalLength + 1]; // +1 for null terminator

    // Explicitly copy safely using std::copy
    char* current = buffer;

    // Copy "Hello "
    std::copy(greetingStart, greetingStart + greetingStartLen, current);
    current += greetingStartLen;

    // Copy the name
    std::copy(name.begin(), name.end(), current);
    current += nameLen;

    // Copy "!"
    std::copy(greetingEnd, greetingEnd + greetingEndLen, current);
    current += greetingEndLen;

    // Null-terminate the string
    *current = '\0';

    // Convert to std::string
    std::string result(buffer);

    // Clean up dynamically allocated memory
    delete[] buffer;

    return result;
}
~~~

## Header

~~~cpp
#include <string>
#pragma once
#ifndef Program020
#define Program020
std::string helloName(std::string name);
#endif Program020
~~~

## Existing test cases

~~~cpp
TEST(test20, helloName) {
	EXPECT_EQ("Hello Gerald!", helloName("Gerald"));
	EXPECT_EQ("Hello Fatima!", helloName("Fatima"));
	EXPECT_EQ("Hello Ed!", helloName("Ed"));
	EXPECT_EQ("Hello Tiffany!", helloName("Tiffany"));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Name Greeting!](https://edabit.com/challenge/MtG39AgXhyeePSiY2)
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

</details>
