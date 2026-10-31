# 057 Both Zero, Negative or Positive

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/057%20Both%20Zero%2C%20Negative%20or%20Positive.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/057%20Both%20Zero%2C%20Negative%20or%20Positive.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test57.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Write a function that returns true if both numbers are:
//Smaller than 0, OR ...
//Greater than 0, OR ...
//Exactly 0
//Otherwise, return false.
#include "057 Both Zero, Negative or Positive.h"
bool isSame(int a, int b) {
	return (a * b > 0) || (a == 0 && b == 0);
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program057
#define Program057
bool isSame(int a, int b);
#endif Program057
~~~

## Existing test cases

~~~cpp
TEST(test57, isSame) {
	EXPECT_EQ(true, isSame(-6, -9));
	EXPECT_EQ(true, isSame(6, 2));
	EXPECT_EQ(false, isSame(6, -999));
	EXPECT_EQ(true, isSame(100, 1));
	EXPECT_EQ(true, isSame(0, 0));
	EXPECT_EQ(true, isSame(-80, -5000));
	EXPECT_EQ(false, isSame(0, 2));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Both Zero, Negative or Positive](https://edabit.com/challenge/8BnYMTRgHwBk75HPG)
Published by [Robotics and coding](https://edabit.com/user/vyjsccgf4QX5xmiuB)

conditions math numbers validation

Write a function that returns `true` if both numbers are:
* Smaller than `0`, OR ...
* Greater than `0`, OR ...
* Exactly `0`

Otherwise, return `false`.

`both(6, 2) ➞ true`

`both(0, 0) ➞ true`

`both(-1, 2) ➞ false`

`both(0, 2) ➞ false`

Inputs will always be two numbers.

### Time Complexity:
The time complexity is _O(1)_. The function performs a constant number of comparisons (`<`, `>` and `==`), regardless of the input values.
The condition essentially checks if both numbers have the same **sign** or are both **zero**. The product of two numbers is positive if and only if both numbers have the same sign (positive or negative), so we can compress it further into a single condition.

### Space Complexity:
The space complexity is _O(1)_. The function uses a fixed amount of space for variables and does not allocate any additional memory.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:jCtTUBEK)

</details>
