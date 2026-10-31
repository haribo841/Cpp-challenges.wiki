# 068 First and Last Character of a String

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/068%20First%20and%20Last%20Character%20of%20a%20String.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/068%20First%20and%20Last%20Character%20of%20a%20String.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test68.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a function that takes a string and returns the concatenated first and last character.
#include "068 First and Last Character of a String.h"
std::string FirstLast(std::string str) {
	std::string result = "";
	result += str[0];
	result += str[str.length() - 1];
	return result;
}
~~~

## Header

~~~cpp
#pragma once
#include <string>
#ifndef Program068
#define Program068
std::string FirstLast(std::string str);
#endif Program068
~~~

## Existing test cases

~~~cpp
TEST(test68, FirstLast) {
	EXPECT_EQ("fa", FirstLast("forza"));
	EXPECT_EQ("ki", FirstLast("kali"));
	EXPECT_EQ("as", FirstLast("always"));
	EXPECT_EQ("le", FirstLast("love"));
	EXPECT_EQ("sl", FirstLast("supernatural"));
	EXPECT_EQ("et", FirstLast("edabit"));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Concatenating First and Last Character of a String](https://edabit.com/challenge/ZepSgKMRwr8cGxMxf)
Published by [Nomore](https://edabit.com/user/p6ESyNjSyY6QbwMDW)

_no C++ implementation_

language_fundamentals strings

Create a function that takes a string and returns the concatenated first and last character.

`FirstLast("forza") ➞ "fa"`

`FirstLast("kali") ➞ "ki"`

`FirstLast("always") ➞ "as"`

`FirstLast("love") ➞ "le"`

`FirstLast("edabit") ➞ "et"`


### Time Complexity:
The time complexity of this function is _O(1)_, as the operations are constant-time regardless of the input string length.

### Space Complexity:
The time complexity of this function is _O(1)_, as the result is always a fixed-size string of 2 characters.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:YFTpxdku)

</details>
