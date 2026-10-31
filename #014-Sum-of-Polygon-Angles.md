# 014 Sum of Polygon Angles

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/014%20Sum%20of%20Polygon%20Angles.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/014%20Sum%20of%20Polygon%20Angles.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test14.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Given an n - sided regular polygon n, return the total sum of internal angles(in degrees).
#include "014 Sum of Polygon Angles.h"
int sumPolygon(int n) {
	return --n * 180;
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program014
#define Program014
int sumPolygon(int n);
#endif Program014
~~~

## Existing test cases

~~~cpp
TEST(test14, Expectations) {
	for (int y = 3; y <= 1000; ++y) {
		int expected_sum = y * 180 - 180;
		std::string x = "EXPECT_EQ(sumPolygon(" + std::to_string(y) + "), " + std::to_string(expected_sum) + ");";
		EXPECT_EQ(sumPolygon(y), expected_sum) << x;
	}
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Sum of Polygon Angles](https://edabit.com/challenge/MjqfxLg3pNv4enF9f)
Published by [Mubashir Hassan](https://edabit.com/user/T6iBEE2jp7f7iEF2P)

functional_programming math numbers

Given an n-sided regular polygon `n`, return the total **sum of internal angles** (in degrees).

`sumPolygon(3) ➞ 180`

`sumPolygon(4) ➞ 360`

`sumPolygon(6) ➞ 720`

`n` will always be greater than 2.

The formula **(n - 2) x 180** gives the sum of all the measures of the angles of an **n-sided** polygon.

### Time Complexity:
The time complexity of the `sumPolygon` function is  _O(1)_.
This involves a single subtraction and multiplication operation, both of which are constant-time operations. Thus, the time complexity is _O(1)_, independent of 𝑛.

### Space Complexity:
The space complexity is also _O(1)_. The function only needs to store the input value 𝑛 and the result of the calculation, both of which require constant space.

![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:LPp0gNHw)

</details>
