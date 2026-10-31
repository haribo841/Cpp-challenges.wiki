# 037 Stack the Boxes

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/037%20Stack%20the%20Boxes.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/037%20Stack%20the%20Boxes.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test37.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Write a function that takes a number n and returns the number of stacked boxes in a model n levels high, visible and invisible.
#include "037 Stack the Boxes.h"
int stackBoxes(int n) {
	return n * n;
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program037
#define Program037
int stackBoxes(int n);
#endif Program037
~~~

## Existing test cases

~~~cpp
TEST(test37, stackBoxes) {
	EXPECT_EQ(1, stackBoxes(1));
	EXPECT_EQ(4, stackBoxes(2));
	EXPECT_EQ(0, stackBoxes(0));
	EXPECT_EQ(25, stackBoxes(5));
	EXPECT_EQ(729, stackBoxes(27));
	EXPECT_EQ(38416, stackBoxes(196));
	EXPECT_EQ(262144, stackBoxes(512));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Stack the Boxes](https://edabit.com/challenge/fjABkcxPwwmo8r2ux)
Published by [Matt](https://edabit.com/user/BkPgkDQGHm66X4Qai)

algebra algorithms logic math numbers

Some of the cubes are hidden behind other cubes. Model one consists of one cube. Model two consists of four cubes, and so on...
Write a function that takes a number `n` and returns the number of stacked boxes in a model `n` levels high, visible and invisible.

`stackBoxes(1) ➞ 1`

`stackBoxes(2) ➞ 4`

`stackBoxes(0) ➞ 0`

Step `n` is a positive integer.

### Time Complexity:
The function calculates the result with the formula `n * n`, or equivalently `n^2`. This single multiplication operation is an _O(1)_time complexity because it completes in constant time, regardless of the value of `n`.

### Space Complexity:
The space complexity is also _O(1)_because the function only stores a single integer (the result), regardless of the size of `n`.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:zDnMSfsh)

</details>
