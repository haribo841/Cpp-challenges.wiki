# 009 Less Than 100

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/009%20Less%20Than%20100.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/009%20Less%20Than%20100.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test9.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Given two numbers, return true if the sum of both numbers is less than 100. Otherwise return false.
#include "009 Less Than 100.h"
bool lessThan100(int a, int b) {
	return a + b < 100;
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program009
#define Program009
bool lessThan100(int a, int b);
bool lessThan100b(int a, int b);
#endif Program009
~~~

## Existing test cases

~~~cpp
TEST(test9, lessThan100) {
	EXPECT_EQ(true, lessThan100(5, 57));
	EXPECT_EQ(false, lessThan100(77, 30));
	EXPECT_EQ(true, lessThan100(0, 59));
	EXPECT_EQ(false, lessThan100(78, 35));
	EXPECT_EQ(true, lessThan100(63, 11));
	EXPECT_EQ(false, lessThan100(37, 99));
	EXPECT_EQ(true, lessThan100(52, 11));
	EXPECT_EQ(false, lessThan100(82, 95));
	EXPECT_EQ(true, lessThan100(17, 44));
	EXPECT_EQ(false, lessThan100(74, 53));
	EXPECT_EQ(true, lessThan100(3, 77));
	EXPECT_EQ(false, lessThan100(25, 80));
	EXPECT_EQ(true, lessThan100(59, 28));
	EXPECT_EQ(false, lessThan100(69, 87));
	EXPECT_EQ(true, lessThan100(10, 45));
	EXPECT_EQ(false, lessThan100(43, 58));
	EXPECT_EQ(true, lessThan100(50, 44));
	EXPECT_EQ(false, lessThan100(74, 89));
	EXPECT_EQ(true, lessThan100(3, 27));
	EXPECT_EQ(false, lessThan100(21, 79));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Less Than 100?](https://edabit.com/challenge/bSvKBepvXpMGP7Fjh)
Published by [Matt](https://edabit.com/user/BkPgkDQGHm66X4Qai)

language_fundamentals math validation

Given two numbers, return `true` if the sum of both numbers is less than 100. Otherwise return `false`.

`lessThan100(22, 15) ➞ true`
`// 22 + 15 = 37`

`lessThan100(83, 34) ➞ false`
`// 83 + 34 = 117`

`lessThan100(3, 77) ➞ true`

### Time Complexity:
_O(1)_, which is constant time complexity.

The function performs a simple addition and a comparison, both executed in constant time.
The time taken for this operation does not depend on the size or value of the input; it is constant.

### Space Complexity:
_O(1)_, which is constant space complexity.

The function uses a fixed amount of space for the input parameters `a` and `b`,and the return value.
No additional memory is allocated dynamically.
The function does not create any data structures or variables that scale with the input size.

![flowchart](https://diagrams.helpful.dev/d/d:Y82xTCz0)

</details>
