# 015 Are the Numbers Equal

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/015%20Are%20the%20Numbers%20Equal.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/015%20Are%20the%20Numbers%20Equal.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test15.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a function that takes two integers and checks if they are equal.
#include "015 Are the Numbers Equal.h"
bool isEqual(int num1, int num2) {
	return num1 == num2;
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program015
#define Program015
bool isEqual(int num1, int num2);
#endif Program015
~~~

## Existing test cases

~~~cpp
TEST(test15, isEqual) {
	EXPECT_EQ(true, isEqual(2, 2));
	EXPECT_EQ(true, isEqual(88, 88));
	EXPECT_EQ(false, isEqual(36, 35));
	EXPECT_EQ(true, isEqual(1, 1));
	EXPECT_EQ(false, isEqual(5, 6));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Are the Numbers Equal?](https://edabit.com/challenge/uSiEPX7YrhNsqtzMr)
Published by [Ibra Jaber](https://edabit.com/user/yRQTxXuCXJTzTBNtr)

conditions language_fundamentals logic

Create a function that takes two integers and checks if they are equal.

`isEqual(5, 6) ➞ false`

`isEqual(1, 1) ➞ true`

`isEqual(36, 35) ➞ false`

### Time Complexity:
The time complexity of the `isEqual` function is  _O(1)_.
Checking if two integers are equal is a constant-time operation that involves a single comparison, independent of the values of `num1` and `num2`.

### Space Complexity:
The space complexity is also _O(1)_. The function only needs to store the input values `num1` and `num2` and a boolean result, which requires constant space.

![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:5AaDKLbK)

</details>
