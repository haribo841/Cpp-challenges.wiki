# 049 Recreating Function

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/049%20Recreating%20Function.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/049%20Recreating%20Function.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test49.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//The abs function returns the absolute value of a number.
//This means that it returns a number's positive value.
//You can think of it as the distance away from zero.
//Create a function that recreates this functionality.
#include "049 Recreating Function.h"
double absolute(double n) {
	return n < 0 ? -n : n;
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program049
#define Program049
double absolute(double n);
#endif Program049
~~~

## Existing test cases

~~~cpp
TEST(test49, absolute) {
	EXPECT_EQ(0, absolute(0));
	EXPECT_EQ(20.5, absolute(20.5));
	EXPECT_EQ(250, absolute(-250));
	EXPECT_EQ(5, absolute(-5));
	EXPECT_EQ(3.14, absolute(-3.14));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Recreating the abs() Function](https://edabit.com/challenge/NompZxQLEtYtrT6h5)
Published by [Robotics and coding](https://edabit.com/user/vyjsccgf4QX5xmiuB)

language_fundamentals math numbers

The `abs` function returns the absolute value of a number. This means that it returns a number's positive value. You can think of it as the distance away from zero.

Create a function that recreates this functionality.

`absolute(-5) ➞ 5`

`absolute(-3.14) ➞ 3.14`

`absolute(250) ➞ 250`

Tests will only include valid numbers.

Inverse of #047 challenge.

### Time Complexity:
The time complexity of this function is _O(1)_. The function performs a single comparison 𝑛<0, which takes _O(1)_. Returning
−𝑛 or 𝑛 is a constant-time operation _O(1)_.

### Space Complexity:
The time complexity of this function is _O(1)_. No additional memory is used apart from the input 𝑛 and the return value.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:siLhO2N8)

</details>
