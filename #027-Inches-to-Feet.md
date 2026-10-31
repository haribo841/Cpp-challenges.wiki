# 027 Inches to Feet

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/027%20Inches%20to%20Feet.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/027%20Inches%20to%20Feet.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test27.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a function that accepts a measurement value in inches and returns the equivalent of the measurement value in feet.
#include "027 Inches to Feet.h"
int inchesToFeet(int inches) {
	return inches/12;
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program027
#define Program027
int inchesToFeet(int inches);
#endif Program027
~~~

## Existing test cases

~~~cpp
TEST(test27, inchesToFeet) {
	EXPECT_EQ(1, inchesToFeet(12));
	EXPECT_EQ(30, inchesToFeet(360));
	EXPECT_EQ(301, inchesToFeet(3612));
	EXPECT_EQ(27, inchesToFeet(324));
	EXPECT_EQ(251, inchesToFeet(3012));
	EXPECT_EQ(0, inchesToFeet(11));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Inches to Feet](https://edabit.com/challenge/sGuHGZP73huvBTT7i)
Published by [Mubashir Hassan](https://edabit.com/user/T6iBEE2jp7f7iEF2P)

language_fundamentals math

Create a function that accepts a measurement value in inches and returns the equivalent of the measurement value in feet.

`inchesToFeet(324) ➞ 27`

`inchesToFeet(12) ➞ 1`

`inchesToFeet(36) ➞ 3`

If inches are under 12, return `0`.

12 inches = 1 foot.

### Time Complexity:
The time complexity of `inchesToFeet` is _O(1)_, or constant time. The function performs a single division operation, which is a constant-time operation that does not depend on the value of `inches`.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires memory for the input integer `inches` and the integer result, both of which use a fixed amount of space.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:AYtNZJTZ)

</details>
