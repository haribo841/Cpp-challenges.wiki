# 033 Profitable Gamble

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/033%20Profitable%20Gamble.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/033%20Profitable%20Gamble.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test33.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a function that takes three arguments prob, prize, pay and returns true if prob * prize > pay; otherwise return false.
#include "033 Profitable Gamble.h"
bool profitableGamble(float prob, int prize, float pay) {
	return (prob * prize) > pay;
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program033
#define Program033
bool profitableGamble(float prob, int prize, float pay);
#endif Program033
~~~

## Existing test cases

~~~cpp
TEST(test33, profitableGamble) {
	EXPECT_EQ(true, profitableGamble(0.2, 50, 9));
	EXPECT_EQ(false, profitableGamble(0.9, 1, 2));
	EXPECT_EQ(true, profitableGamble(0.9, 3, 2));
	EXPECT_EQ(true, profitableGamble(0.33, 10, 3.30));
	EXPECT_EQ(false, profitableGamble(0, 1000, 0.01));
	EXPECT_EQ(true, profitableGamble(0.1, 1000, 7));
	EXPECT_EQ(false, profitableGamble(0, 0, 0));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Profitable Gamble](https://edabit.com/challenge/KWHHhfYMDEEvASK6G)
Published by [Helen Yu](https://edabit.com/user/mNMQvcxKSSvqqMYCH)

conditions math validation

Create a function that takes three arguments `prob`, `prize`, `pay` and returns `true` if `prob * prize > pay`; otherwise return `false`.

To illustrate:

`profitableGamble(0.2, 50, 9)`

... should yield `true`, since the net profit is 1 (0.2 * 50 - 9), and 1 > 0.

`profitableGamble(0.2, 50, 9) ➞ true`

`profitableGamble(0.9, 1, 2) ➞ false`

`profitableGamble(0.9, 3, 2) ➞ true`

FPS stands for "frames per second" and it's the number of frames a computer screen shows every second.

A profitable gamble is a game that yields a positive net profit, where net profit is calculated in the following manner: net_outcome = probability_of_winning * prize - cost_of_playing.

### Time Complexity:
The time complexity of `profitableGamble` is _O(1)_, or constant time, because it performs a fixed number of arithmetic operations and a comparison, none of which depend on the input values of `prob`, `prize`, or `pay`.

### Space Complexity:
The space complexity is also _O(1)_, as it only requires space for the input parameters (`prob`, `prize`, `pay`) and the boolean result, which all occupy a constant amount of memory.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:q1AMeQqA)

</details>
