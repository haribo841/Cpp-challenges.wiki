# 032 Frames Per Second

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/032%20Frames%20Per%20Second.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/032%20Frames%20Per%20Second.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test32.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a function that returns the number of frames shown in a given number of minutes for a certain FPS.
#include "032 Frames Per Second.h"
int frames(int minutes, int fps) {
	return 60 * minutes * fps;
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program032
#define Program032
int frames(int minutes, int fps);
#endif Program032
~~~

## Existing test cases

~~~cpp
TEST(test32, frames) {
	EXPECT_EQ(60, frames(1, 1));
	EXPECT_EQ(600, frames(10, 1));
	EXPECT_EQ(15000, frames(10, 25));
	EXPECT_EQ(1800000, frames(500, 60));
	EXPECT_EQ(0, frames(0, 60));
	EXPECT_EQ(5940, frames(99, 1));
	EXPECT_EQ(1759800, frames(419, 70));
	EXPECT_EQ(102960, frames(52, 33));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Frames Per Second](https://edabit.com/challenge/3vfSPbjTxjLDjeDzz)
Published by [NoisNette](https://edabit.com/user/eMuCpJ2spXWkJjWNz)

algorithms language_fundamentals math numbers

Create a function that returns the number of frames shown in a given number of minutes for a certain FPS.

`frames(1, 1) ➞ 60`

`frames(10, 1) ➞ 600`

`frames(10, 25) ➞ 15000`

FPS stands for "frames per second" and it's the number of frames a computer screen shows every second.

### Time Complexity:
The time complexity of `frames` is _O(1)_, or constant time, as it involves a fixed number of multiplications, which do not depend on the values of `minutes` or `fps`.

### Space Complexity:
The space complexity is also _O(1)_, since the function only requires memory for the input integers `minutes`, `fps`, and the result, all of which use a constant amount of space.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:9ejwtwdk)

</details>
