# 026 Maximum Edge of a Triangle

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/026%20Maximum%20Edge%20of%20a%20Triangle.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/026%20Maximum%20Edge%20of%20a%20Triangle.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test26.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a function that finds the maximum range of a triangle's third edge, where the side lengths are all integers.
#include "026 Maximum Edge of a Triangle.h"
int nextEdge(int side1, int side2) {
	return (side1 + side2) - 1;
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program026
#define Program026
int nextEdge(int side1, int side2);
#endif Program026
~~~

## Existing test cases

~~~cpp
TEST(test26, nextEdge) {
	EXPECT_EQ(8, nextEdge(5, 4));
	EXPECT_EQ(10, nextEdge(8, 3));
	EXPECT_EQ(15, nextEdge(7, 9));
	EXPECT_EQ(13, nextEdge(10, 4));
	EXPECT_EQ(8, nextEdge(7, 2));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Maximum Edge of a Triangle](https://edabit.com/challenge/56XXwAkLJGbEccYfn)
Published by [Matt](https://edabit.com/user/BkPgkDQGHm66X4Qai)

algorithms math numbers

Create a function that finds the maximum range of a triangle's third edge, where the side lengths are all integers.

`nextEdge(8, 10) ➞ 17`

`nextEdge(5, 7) ➞ 11`

`nextEdge(9, 2) ➞ 10`

`(side1 + side2) - 1` = maximum range of third edge.

The side lengths of the triangle are positive integers.

Don't forget to `return` the result.

### Time Complexity:
The time complexity of `nextEdge` is _O(1)_, or constant time. The function performs a single addition and a subtraction, both of which are constant-time operations, independent of the values of `side1` and `side2`.

### Space Complexity:
The space complexity is also _O(1)_. The function requires space for the integer inputs `side1` and `side2` and the integer result, all of which use a constant amount of memory.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:RFFJ8eZr)

</details>
