# 018 Basketball Points

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/018%20Basketball%20Points.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/018%20Basketball%20Points.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test18.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//You are counting points for a basketball game,
//given the amount of 3-pointers scored and 2-pointers scored,
//find the final points for the team and return that value
//([2 -pointers scored, 3-pointers scored]).
#include "018 Basketball Points.h"
int points(int twoPointers, int threePointers) {
	return (twoPointers << 1) + 3 * threePointers;
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program018
#define Program018
int points(int twoPointers, int threePointers);
#endif Program018
~~~

## Existing test cases

~~~cpp
TEST(test18, points) {
	EXPECT_EQ(5, points(1, 1));
	EXPECT_EQ(8, points(1, 2));
	EXPECT_EQ(7, points(2, 1));
	EXPECT_EQ(10, points(2, 2));
	EXPECT_EQ(1398, points(69, 420));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Basketball Points](https://edabit.com/challenge/xiFyGg3F2FNKQtN8N)
Published by [Mubashir Hassan](https://edabit.com/user/T6iBEE2jp7f7iEF2P)

language_fundamentals math numbers

You are counting points for a basketball game, given the amount of 3-pointers scored and 2-pointers scored, find the final points for the team and return that value (2 -pointers scored, 3-pointers scored).

`points(1, 1) ➞ 5`

`points(7, 5) ➞ 29`

`points(38, 8) ➞ 100`

### Time Complexity:
The time complexity of `points` is _O(1)_, or constant time. This is because the function only performs a fixed number of operations (multiplications and an addition), regardless of the values of `twoPointers` and `threePointers`.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires space to store the input integers `twoPointers` and `threePointers`, along with the final integer result, all of which use a fixed amount of memory.

![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:EgiINWwh)

</details>
