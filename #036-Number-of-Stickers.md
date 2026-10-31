# 036 Number of Stickers

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/036%20Number%20of%20Stickers.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/036%20Number%20of%20Stickers.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test36.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Given a Rubik's Cube with a side length of n, return the number of individual stickers that are needed to cover the whole cube.
//The Rubik's cube of side length 1 has 6 stickers.
//The Rubik's cube of side length 2 has 24 stickers.
//The Rubik's cube of side length 3 has 54 stickers.
#include "036 Number of Stickers.h"
int howManyStickers(int n) {
	return n * n * 6;
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program036
#define Program036
int howManyStickers(int n);
#endif Program036
~~~

## Existing test cases

~~~cpp
TEST(test36, howManyStickers) {
	EXPECT_EQ(6, howManyStickers(1));
	EXPECT_EQ(24, howManyStickers(2));
	EXPECT_EQ(54, howManyStickers(3));
	EXPECT_EQ(96, howManyStickers(4));
	EXPECT_EQ(150, howManyStickers(5));
	EXPECT_EQ(216, howManyStickers(6));
	EXPECT_EQ(294, howManyStickers(7));
	EXPECT_EQ(384, howManyStickers(8));
	EXPECT_EQ(486, howManyStickers(9));
	EXPECT_EQ(600, howManyStickers(10));
	EXPECT_EQ(726, howManyStickers(11));
	EXPECT_EQ(864, howManyStickers(12));
	EXPECT_EQ(1014, howManyStickers(13));
	EXPECT_EQ(1176, howManyStickers(14));
	EXPECT_EQ(1350, howManyStickers(15));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Number of Stickers](https://edabit.com/challenge/2STCnKx6TBEkGJiXe)
Published by [Mubashir Hassan](https://edabit.com/user/T6iBEE2jp7f7iEF2P)

algebra math

Given a Rubik's Cube with a side length of `n`, return the number of individual stickers that are needed to cover the whole cube.

* The Rubik's cube of side length `1` has **6 stickers**.
* The Rubik's cube of side length `2` has **24 stickers**.
* The Rubik's cube of side length `3` has **54 stickers**.

`howManyStickers(1) ➞ 6`

`howManyStickers(2) ➞ 24`

`howManyStickers(3) ➞ 54`

Keep in mind there are 6 faces to keep track of.

Expect only positive whole numbers.

### Time Complexity:
The time complexity of `howManyStickers` is _O(1)_, or constant time, because it only performs a few basic arithmetic operations that do not depend on the value of _n_ in terms of iteration or recursion.

### Space Complexity:
The space complexity is also _O(1)_, as it only uses a fixed amount of memory to store the input parameter _n_ and the result.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:ShMzPP36)

</details>
