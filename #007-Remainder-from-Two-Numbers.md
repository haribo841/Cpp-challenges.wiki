# 007 Remainder from Two Numbers

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/007%20Remainder%20from%20Two%20Numbers.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/007%20Remainder%20from%20Two%20Numbers.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test7.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
/*There is a single operator in C#, capable of providing the remainder of a division operation.
Two numbers are passed as parameters. The first parameter divided by the second parameter will
have a remainder, possibly zero. Return that value.*/
#include "007 Remainder from Two Numbers.h"
int remainder(int x, int y) {
	return x % y;
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program007
#define Program007
int remainder(int x, int y);
#endif Program007
~~~

## Existing test cases

~~~cpp
TEST(test7, remainder) {
	EXPECT_EQ(1, remainder(7, 2));
	EXPECT_EQ(3, remainder(3, 4));
	EXPECT_EQ(-9, remainder(-9, -45));
	EXPECT_EQ(0, remainder(5, 5));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Return the Remainder from Two Numbers](https://edabit.com/challenge/bTrM8t39vjrAtYytA)
Published by [Helen Yu](https://edabit.com/user/mNMQvcxKSSvqqMYCH)

math numbers

There is a single operator in C++, capable of providing the remainder of a division operation. Two numbers are passed as parameters. The first parameter divided by the second parameter will have a remainder, possibly zero. Return that value.

`remainder(1, 3) ➞ 1`

`remainder(3, 4) ➞ 3`

`remainder(-9, 45) ➞ -9`

`remainder(5, 5) ➞ 0`

Notes
* The tests only use positive and negative integers.
* Don't forget to return the result.

### Time Complexity
_O(1)_, which is constant time complexity.

The modulus operation is a simple arithmetic operation that computes the remainder of `x` divided by `y`.
The time taken for this operation does not depend on the size or value of the input; it is constant.

### Space Complexity
_O(1)_, which is constant space complexity.

The function uses a fixed amount of space for the input parameters `x` and `x`, and the return value.
No additional memory is allocated dynamically.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczPiVZnZMlz2EVbMAKvgJR2llIC4uIpyzYOfiJ9mJe3J9u_sFNScHuOK6BsFPsRsvJbYHOz-ae4gVYV9Y1hXZocbKN_Vd5lUiBDj4itw6o6UaUQ-FQA8zKqda64U1ffkBdOd2lWqq5Md6bU2SGH9orM6=w1560-h612-s-no-gm?authuser=4)

</details>
