# 039 Check Whether a Given Number Is Odd

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/039%20Check%20Whether%20a%20Given%20Number%20Is%20Odd.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/039%20Check%20Whether%20a%20Given%20Number%20Is%20Odd.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test39.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Mubashir has written the function isOdd() to check if a given number is odd or not.
//Unfortunately, the function does not return the correct result for all the inputs.
//Help him fix the error.
#include "039 Check Whether a Given Number Is Odd.h"
bool isOdd(int num) {
	return num % 2 != 0;
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program039
#define Program039
bool isOdd(int num);
#endif Program039
~~~

## Existing test cases

~~~cpp
TEST(test39, isOdd) {
	EXPECT_EQ(true, isOdd(-5));
	EXPECT_EQ(false, isOdd(-50));
	EXPECT_EQ(false, isOdd(0));
	EXPECT_EQ(true, isOdd(25));
	EXPECT_EQ(true, isOdd(-19));
	EXPECT_EQ(false, isOdd(12));
	EXPECT_EQ(true, isOdd(23));
	EXPECT_EQ(true, isOdd(-71));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Fix the Error: Check Whether a Given Number Is Odd](https://edabit.com/challenge/rSzbxacNxrQmfpqPq)
Published by [Mubashir Hassan](https://edabit.com/user/T6iBEE2jp7f7iEF2P)

bugs data_structures numbers validation

Éowyn has written the function `isOdd()` to check if a given number is odd or not. Unfortunately, the function does not return the correct result for all the inputs. Help her fix the error.

`isOdd(-5) ➞ true`

`isOdd(25) ➞ true`

`isOdd(0) ➞ false`

All the inputs will only be integers.

### Time Complexity:
The modulo operation `%` and comparison `!=` are **O(1)** operations, so this function operates in **O(1)** time.

### Space Complexity:
The function uses a constant amount of space to store the integer `num`, which means the **space complexity is O(1)**.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:HuTMnQ9x)

</details>
