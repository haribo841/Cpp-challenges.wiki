# 056 Check String for Spaces

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/056%20Check%20String%20for%20Spaces.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/056%20Check%20String%20for%20Spaces.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test56.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a function that returns true if a string contains any spaces.
#include "056 Check String for Spaces.h"
bool HasSpaces(std::string str) {
    for (char ch : str) {
        if (ch == ' ')return  true;
    }
    return  false;
}
~~~

## Header

~~~cpp
#pragma once
#include <string>
#ifndef Program056
#define Program056
bool HasSpaces(std::string str);
#endif Program056
~~~

## Existing test cases

~~~cpp
TEST(test56, HasSpaces) {
	EXPECT_EQ(false, HasSpaces("Foo"));
	EXPECT_EQ(true, HasSpaces("Foo bar"));
	EXPECT_EQ(true, HasSpaces("Foo "));
	EXPECT_EQ(true, HasSpaces(" Foo"));
	EXPECT_EQ(true, HasSpaces(" "));
	EXPECT_EQ(false, HasSpaces(""));
	EXPECT_EQ(false, HasSpaces(",./;'[]-="));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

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

</details>
