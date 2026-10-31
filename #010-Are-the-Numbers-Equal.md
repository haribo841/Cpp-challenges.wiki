# 010 Are the Numbers Equal

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/010%20Are%20the%20Numbers%20Equal.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/010%20Are%20the%20Numbers%20Equal.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test10.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a function that takes two integers and checks if they are equal.
#include "010 Are the Numbers Equal.h"
bool isSameNum(int num1, int num2) {
	return num1 == num2;
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program010
#define Program010
bool isSameNum(int num1, int num2);
#endif Program010
~~~

## Existing test cases

~~~cpp
TEST(test10, isSameNum) {
	EXPECT_EQ(false, isSameNum(4, 8));
	EXPECT_EQ(true, isSameNum(2, 2));
	EXPECT_EQ(false, isSameNum(0, 8));
	EXPECT_EQ(true, isSameNum(1, 1));
	EXPECT_EQ(false, isSameNum(12, 3));
	EXPECT_EQ(false, isSameNum(5, 98));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Are the Numbers Equal?](https://edabit.com/challenge/FZK5rECZMiqu9bv9i)
Published by [Matt](https://edabit.com/user/BkPgkDQGHm66X4Qai)

conditions language_fundamentals logic

Create a function that takes two integers and checks if they are equal.

`IsEqual(5, 6) ➞ false`

`IsEqual(1, 1) ➞ true`

`IsEqual(36, 35) ➞ false`

### Time Complexity:
_O(1)_, which is constant time complexity.

The function performs a single comparison, executed in constant time.
The time taken for this operation does not depend on the size or value of the input; it is constant.

### Space Complexity:
_O(1)_, which is constant space complexity.

The function uses a fixed amount of space for the input parameters `num1` and `num2`,and the return value.
No additional memory is allocated dynamically.

The function does not create any data structures or variables that scale with the input size.

![flowchart](https://diagrams.helpful.dev/d/d:smbRXEXU)

</details>
