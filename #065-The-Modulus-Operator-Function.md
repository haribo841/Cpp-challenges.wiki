# 065 The Modulus Operator Function

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/065%20The%20Modulus%20Operator%20Function.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/065%20The%20Modulus%20Operator%20Function.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test65.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a function that will work as the modulus operator % without using the modulus operator.
//The modulus operator is a way to determine the remainder of a division operation.
// Instead of returning the result of the division, the modulo operation returns the whole number remainder.
#include "065 The Modulus Operator Function.h"
int mod(int a, int b) {
	return a - (a / b) * b;
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program065
#define Program065
int mod(int a, int b);
#endif Program065
~~~

## Existing test cases

~~~cpp
TEST(test65, mod) {
	EXPECT_EQ(0, mod(0, 3));
	EXPECT_EQ(1, mod(1, 3));
	EXPECT_EQ(2, mod(5, 3));
	EXPECT_EQ(4, mod(4, 5));
	EXPECT_EQ(3, mod(218, 5));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [The Modulus Operator Function](https://edabit.com/challenge/zeZA84cv7d7NBgCrG)
Published by [christos Merinopoulos](https://edabit.com/user/CBwziWoAPy7qfE5MM)

functional_programming

Create a function that will work as the modulus operator `%` without using the modulus operator. The modulus operator is a way to determine the remainder of a division operation. Instead of returning the result of the division, the modulo operation returns the whole number remainder.

`mod(5, 2) ➞ 1`

`mod(218, 5) ➞ 3`

`mod(6, 3) ➞ 0`

Don't use the `%` operator to return the results.

### Time Complexity:
The time complexity of this function is _O(1)_ since the calculation involves a fixed number of arithmetic operations.

### Space Complexity:
The time complexity of this function is _O(1)_, as no additional data structures or memory are used.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:MvSYmzBw)

</details>
