# 022 Football Points

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/022%20Football%20Points.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/022%20Football%20Points.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test22.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a function that takes the number of wins, draws and losses and calculates the number of points a football team has obtained so far.
//wins get 3 points
//draws get 1 point
//losses get 0 points
#include "022 Football Points.h"
int footballPoints(int wins, int draws, int losses) {
	return wins * 3 + draws;
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program022
#define Program022
int footballPoints(int wins, int draws, int losses);
#endif Program022
~~~

## Existing test cases

~~~cpp
TEST(test22, footballPoints) {
	EXPECT_EQ(5, footballPoints(1, 2, 3));
	EXPECT_EQ(20, footballPoints(5, 5, 5));
	EXPECT_EQ(3, footballPoints(1, 0, 0));
	EXPECT_EQ(0, footballPoints(0, 0, 15));
	EXPECT_EQ(7, footballPoints(0, 7, 0));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Football Points](https://edabit.com/challenge/XEx3AmFm8rnS3eoJ9)
Published by [christos Merinopoulos](https://edabit.com/user/CBwziWoAPy7qfE5MM)

algebra math numbers

Create a function that takes the number of `wins`, `draws` and `losses` and calculates the number of points a football team has obtained so far.
* `wins` get 3 points
* `draws` get 1 point
* `losses` get 0 points

`footballPoints(3, 4, 2) ➞ 13`

`footballPoints(5, 0, 2) ➞ 15`

`footballPoints(0, 0, 1) ➞ 0`

Inputs will be numbers greater than or equal to `0`.

### Time Complexity:
The time complexity of `footballPoints` is _O(1)_, or constant time. This is because the function performs a fixed number of operations (multiplications and additions), independent of the values of `wins`, `draws`, and `losses`.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires space for the input integers `wins`, `draws`, `losses`, and the integer result, all of which use a constant amount of memory.

![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:isY4M797)

</details>
