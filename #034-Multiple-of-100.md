# 034 Multiple of 100

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/034%20Multiple%20of%20100.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/034%20Multiple%20of%20100.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test34.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a function that takes an integer and returns true if it's divisible by 100, otherwise return false.
#include "034 Multiple of 100.h"
bool divisibleByHundred(int num) {
	return num%100==0;
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program034
#define Program034
bool divisibleByHundred(int num);
#endif Program034
~~~

## Existing test cases

~~~cpp
TEST(test34, divisibleByHundred) {
	EXPECT_EQ(false, divisibleByHundred(1));
	EXPECT_EQ(true, divisibleByHundred(100));
	EXPECT_EQ(true, divisibleByHundred(1000));
	EXPECT_EQ(true, divisibleByHundred(111000));
	EXPECT_EQ(false, divisibleByHundred(-1));
	EXPECT_EQ(true, divisibleByHundred(0));
	EXPECT_EQ(true, divisibleByHundred(-100));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Multiple of 100](https://edabit.com/challenge/b3tArYGfMfmq78MoS)
Published by [Helen Yu](https://edabit.com/user/mNMQvcxKSSvqqMYCH)

algebra conditions math validation

Create a function that takes an integer and returns `true` if it's divisible by 100, otherwise return `false`.

`divisible(1) ➞ false`

`divisible(1000) ➞ true`

`divisible(100) ➞ true`

Don't forget to `return` the result.

### Time Complexity:
The time complexity of `divisibleByHundred` is _O(1)_, or constant time, as it involves only a single modulus operation, which does not depend on the value of `num`.

### Space Complexity:
The space complexity is also _O(1)_, since the function only requires memory for the input integer `num` and the boolean result, all of which occupy a constant amount of space.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:dLUmqwmJ)

</details>
