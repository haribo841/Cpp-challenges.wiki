# 001 Sum of Two Numbers

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/001%20Sum%20of%20Two%20Numbers.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/001%20Sum%20of%20Two%20Numbers.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test1.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a function that takes two numbers as arguments and returns their sum.
#include "001 Sum of Two Numbers.h"
int addition(int a, int b) {
	return a + b;
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program001
#define Program001
int addition(int a, int b);
#endif Program001
~~~

## Existing test cases

~~~cpp
TEST(test1, addition) {
	EXPECT_EQ(5, addition(2, 3));
	EXPECT_EQ(-9, addition(-3, -6));
	EXPECT_EQ(10, addition(7, 3));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Return the Sum of Two Numbers](https://edabit.com/challenge/SFzHtm63XT6EYNHWY)
Published by [Alex Golubov](https://edabit.com/user/2fczN3Aos7Gunvg4k)

algebra language_fundamentals math numbers

Create a function that takes two numbers as arguments and returns their sum.

`addition(3, 2) ➞ 5`

`addition(-3, -6) ➞ -9`

`addition(7, 3) ➞ 10`

* Don't forget to `return` the result.

### Time Complexity
_O(1)_, which is constant time complexity.

Single Operation: The function performs a single addition operation, which takes a constant amount of time regardless of the input values a and b.

### Space Complexity
_O(1)_, which is constant space complexity.

Fixed Space Usage: The function uses a fixed amount of space to store the two input integers and the result of their addition. No additional memory is allocated dynamically.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczMquxAnnjUpp4CFrb56mCxvPITwgGB39tn4s1XDDyktwCblflCj7DqXMVjfwpeoz2zE31sAs4_XmznkSoHDb92oY0iWfuv9N541Py_FMMdizAz-Z8rTjSb8sVlW1jthoDxZ75bJgU6ZfHDuNWfiLl8N=w1560-h612-s-no-gm?authuser=4)

</details>
