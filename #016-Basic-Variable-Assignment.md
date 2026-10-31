# 016 Basic Variable Assignment

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/016%20Basic%20Variable%20Assignment.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/016%20Basic%20Variable%20Assignment.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test16.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//A student learning C++ was trying to make a function.
// His code should concatenate a passed string name with string "Edabit" and store it in a variable called result.
// He needs your help to fix this code.
#include "016 Basic Variable Assignment.h"
std::string nameString(std::string name) {
	std::string b = "Edabit";
	std::string result = name + b;
	return result;
}
~~~

## Header

~~~cpp
#include <string>
#pragma once
#ifndef Program016
#define Program016
std::string nameString(std::string name);
#endif Program016
~~~

## Existing test cases

~~~cpp
TEST(test16, nameString) {
	EXPECT_EQ("MubashirEdabit", nameString("Mubashir"));
	EXPECT_EQ("MattEdabit", nameString("Matt"));
	EXPECT_EQ("C++Edabit", nameString("C++"));
	EXPECT_EQ("AirforceEdabit", nameString("Airforce"));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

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

</details>
