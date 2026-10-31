# 044 Empty String

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/044%20Empty%20String.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/044%20Empty%20String.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test44.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a function that returns true if a string is empty and false otherwise.
#include "044 Empty String.h"
bool isEmpty(std::string str) {
	return str.empty();
}
~~~

## Header

~~~cpp
#pragma once
#include <string>
#ifndef Program044
#define Program044
bool isEmpty(std::string str);
#endif Program044
~~~

## Existing test cases

~~~cpp
TEST(test44, isEmpty) {
	EXPECT_EQ(true, isEmpty(""));
	EXPECT_EQ(false, isEmpty(" "));
	EXPECT_EQ(false, isEmpty("            "));
	EXPECT_EQ(false, isEmpty("38215"));;
	EXPECT_EQ(false, isEmpty("afjabsdf"));
	EXPECT_EQ(false, isEmpty("!?@&"));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Is the String Empty?](https://edabit.com/challenge/MF97Xr4QJJmNLtDhy)
Published by [Helen Yu](https://edabit.com/user/mNMQvcxKSSvqqMYCH)

language_fundamentals strings validation

Create a function that returns `true` if a string is empty and `false` otherwise.

`isEmpty("") ➞ true`

`isEmpty(" ") ➞ false`

`isEmpty("a") ➞ false`

A string containing only whitespaces `" "` does **not** count as empty.

Don't forget to `return` the result.

### Time Complexity:
The time complexity of this function is _O(1)_. The `std::string::empty()` function checks whether the string's size is 0. This is implemented in constant time because `std::string` internally keeps track of its size.

### Space Complexity:
The time complexity of this function is _O(1)_. The function uses no additional memory except for the string input, which is passed by value or reference (depending on usage). Internally, no extra memory is allocated for the check.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:f12BgtyL)

</details>
