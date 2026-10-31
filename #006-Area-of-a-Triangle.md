# 006 Area of a Triangle

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/006%20Area%20of%20a%20Triangle.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/006%20Area%20of%20a%20Triangle.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test6.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Write a function that takes the base and height of a triangle and return its area.
#include "006 Area of a Triangle.h"
int triArea(int base, int height) {
	return base * height >> 1;
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program006
#define Program006
int triArea(int base, int height);
#endif Program006
~~~

## Existing test cases

~~~cpp
TEST(test6, triArea) {
	EXPECT_EQ(3, triArea(3, 2));
	EXPECT_EQ(10, triArea(5, 4));
	EXPECT_EQ(50, triArea(10, 10));
	EXPECT_EQ(0, triArea(0, 60));
	EXPECT_EQ(66, triArea(12, 11));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Area of a Triangle](https://edabit.com/challenge/HvYiBXgfPtnDHitym)
Published by [Helen Yu](https://edabit.com/user/mNMQvcxKSSvqqMYCH)

geometry math numbers

Write a function that takes the base and height of a triangle and `return` its area.

`triArea(3, 2) ➞ 3`

`triArea(7, 4) ➞ 14`

`triArea(10, 10) ➞ 50`

Notes

* The area of a triangle is: `(base * height) / 2`

* Don't forget to return the result.


### Time Complexity
_O(1)_, which is constant time complexity.

The function performs a few basic arithmetic operations (multiplication and division) and returns the result.
The time taken for this operation does not depend on the size or value of the input; it is constant.

### Space Complexity
_O(1)_, which is constant space complexity.

The function uses a fixed amount of space for the input parameters `base` and `height`, and the return value.
No additional memory is allocated dynamically.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczNnkMuGwY-CZyyoW8e7wkBJYS9GcZyU_cqDRCNTGaor3-BJP1ED0GWuiBOV6-Q24o6AgomZ3aSfkwHnkLFEkYZE8HLd-Z7yZtMSBfACQx2yRy0s8YTDAlz0QoineTq1RtmgpwlT2vZFo_E1I4TnVBqr=w1560-h612-s-no-gm?authuser=4)

The bitwise right shift approach is faster than the arithmetic division for dividing by 2 when inputs are guaranteed to be non-negative. However, remember that bitwise shifts can give incorrect results if the product of base * height is negative, as it doesn't handle rounding in the same way.

</details>
