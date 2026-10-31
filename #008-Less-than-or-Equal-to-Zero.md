# 008 Less than or Equal to Zero

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/008%20Less%20than%20or%20Equal%20to%20Zero.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/008%20Less%20than%20or%20Equal%20to%20Zero.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test8.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a function that takes a number as its only argument and returns true if it's less than or equal to zero, otherwise return false.
#include "008 Less than or Equal to Zero.h"
bool lessThanOrEqualToZero(int num) {
	return num <= 0;
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program008
#define Program008
bool lessThanOrEqualToZero(int num);
#endif Program008
~~~

## Existing test cases

~~~cpp
TEST(test8, lessThanOrEqualToZero) {
	EXPECT_EQ(false, lessThanOrEqualToZero(5));
	EXPECT_EQ(true, lessThanOrEqualToZero(0));
	EXPECT_EQ(true, lessThanOrEqualToZero(-5));
	EXPECT_EQ(false, lessThanOrEqualToZero(1));
	EXPECT_EQ(false, lessThanOrEqualToZero(2));
	EXPECT_EQ(false, lessThanOrEqualToZero(10000));
	EXPECT_EQ(false, lessThanOrEqualToZero(1));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Is the Number Less than or Equal to Zero?](https://edabit.com/challenge/7KFAJSSp3pmE8bHhK)
Published by [Alex Golubov](https://edabit.com/user/2fczN3Aos7Gunvg4k)

conditions language_fundamentals validation

Create a function that takes a number as its only argument and returns `true` if it's less than or equal to zero, otherwise return `false`.

`lessThanOrEqualToZero(5) ➞ false`

`lessThanOrEqualToZero(0) ➞ true`

`lessThanOrEqualToZero(2) ➞ false`

Notes
Don't forget to return the result.


### Time Complexity:
_O(1)_, which is constant time complexity.

The function performs a single comparison executed in constant time.
The time taken for this operation does not depend on the size or value of the input; it is constant.

### Space Complexity:
_O(1)_, which is constant space complexity.

The function uses a fixed amount of space for the input parameter `num` and the return value.
No additional memory is allocated dynamically.
The function does not create any data structures or variables that scale with the input size.

![flowchart](https://diagrams.helpful.dev/d/d:7f4JUqSj)

</details>
