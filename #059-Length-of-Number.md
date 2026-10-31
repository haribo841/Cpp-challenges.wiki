# 059 Length of Number

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/059%20Length%20of%20Number.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/059%20Length%20of%20Number.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test59.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a function that takes a number n and returns its length.
#include "059 Length of Number.h"
int Length(int n) {
	int count = 0;
	while (n > 0)
	{
		n /= 10;
		count++;
	}
	return count;
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program059
#define Program059
int Length(int n);
#endif Program059
~~~

## Existing test cases

~~~cpp
TEST(test59, Length) {
	EXPECT_EQ(2, Length(12));
	EXPECT_EQ(4, Length(6000));
	EXPECT_EQ(3, Length(314));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Length of Number](https://edabit.com/challenge/52GYrbMJsMk3BrCeu)
Published by [Someone1](https://edabit.com/user/bi7cvQ3sziZHxhXJa)

_no C++ implementation_

numbers

Create a function that takes a number n and returns its length.

`Length(10) ➞ 2`

`Length(5000) ➞ 4`

`Length(0) ➞ 1`

### Time Complexity:
**Approach 1: Mathematical Calculation**

Overall Time Complexity is _O(log n)_.
* The number of iterations in the while loop is equal to the number of digits in 𝑛.
* If the number has 𝑑 digits, the loop runs 𝑑 times. Division by 10 is an _O(1)_ operation.
* _O(d)_, where 𝑑 is the number of digits in 𝑛. For a number 𝑛, 𝑑=⌊log⁡<sub>10</sub>(𝑛)⌋+1.

**Approach 2: Using Logarithms**
1. **Logarithm Calculation**: Calculating the base-10 logarithm of 𝑛 (`log10(n)`) is a constant-time operation, as the logarithm is computed directly via hardware or optimized libraries.
2. **Flooring and Adding**: These are basic arithmetic operations, which are also _O(1)_.

### Space Complexity:

The function uses a fixed amount of extra space:
*  Integer variables `count` and `n` for computation, so _O(1)_.

Approach 1![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:Kb8PR6Yx)

Approach 2![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:WV6gUekc)

</details>
