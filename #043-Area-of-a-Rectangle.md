# 043 Area of a Rectangle

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/043%20Area%20of%20a%20Rectangle.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/043%20Area%20of%20a%20Rectangle.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test43.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a function that calculates the area of a rectangle. If the arguments are invalid, your function must return -1.
#include "043 Area of a Rectangle.h"
int area(int h, int w) {
	return h <= 0 || w <= 0 ? -1 : h * w;
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program043
#define Program043
int area(int h, int w);
#endif Program043
~~~

## Existing test cases

~~~cpp
TEST(test43, area) {
	EXPECT_EQ(15, area(5, 3));
	EXPECT_EQ(40, area(8, 5));
	EXPECT_EQ(20, area(5, 4));
	EXPECT_EQ(100000000, area(10000, 10000));
	EXPECT_EQ(-1, area(-2, -5));
	EXPECT_EQ(-1, area(0, 3));
	EXPECT_EQ(-1, area(5, -3));
	EXPECT_EQ(-1, area(0, 1));
	EXPECT_EQ(-1, area(-1, 0));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Area of a Rectangle](https://edabit.com/challenge/gsWvnP9qysZmQiLCC)
Published by [Mircea Feder](https://edabit.com/user/hH68tRERcMkzpzp7X)

algebra geometry math

Create a function that calculates the area of a rectangle. If the arguments are invalid, your function must return `-1`.

`area(3, 4) ➞ 12`

`area(10, 11) ➞ 110`

`area(-1, 5) ➞ -1`

`area(0, 2) ➞ -1`

### Time Complexity:
The time complexity of this function is _O(1)_. The function checks if `h` and `w` are valid dimensions using the condition `h <= 0 || w <= 0`. These are constant-time checks, taking **O(1)**. Multiplication of two integers `h * w` is also a constant-time operation, taking **O(1)**.

### Space Complexity:
The time complexity of this function is _O(1)_. The function does not allocate any additional memory beyond the input variables `h` and `w`.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:qCjfanaN)

</details>
