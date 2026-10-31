# 089 True Count

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/089%20True%20Count.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/089%20True%20Count.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test89.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a function which returns the number of true values there are in an array.
#include "089 True Count.h"
int countTrue(std::vector<bool> arr) {
	int result = 0;
	for (int i : arr) {
		if (i) {
			result++;
		}
	}
	return result;
}
~~~

## Header

~~~cpp
#pragma once
#include <vector>
#ifndef Program089
#define Program089
int countTrue(std::vector<bool> arr);
#endif Program089
~~~

## Existing test cases

~~~cpp
TEST(test89, countTrue) {
	EXPECT_EQ(2, countTrue({ true, false, false, true, false }));
	EXPECT_EQ(0, countTrue({ false, false, false, false }));
	EXPECT_EQ(0, countTrue({}));
	EXPECT_EQ(8, countTrue({ false, false, true, true, false, false, false, true, true, true, true, false, true, true, false }));
	EXPECT_EQ(3, countTrue({ true, false, true, true, false, false, false, false, false }));
	EXPECT_EQ(8, countTrue({ false, true, true, false, true, true, false, true, false, true, false, true, false, true, false }));
	EXPECT_EQ(6, countTrue({ true, false, true, true, true, false, true, true, false, false }));
	EXPECT_EQ(3, countTrue({ false, false, false, false, true, false, true, false, true, false, false }));
	EXPECT_EQ(3, countTrue({ true, false, false, false, true, false, false, true, false, false, false }));
	EXPECT_EQ(4, countTrue({ true, true, false, true, false, false, false, false, true, false }));
	EXPECT_EQ(9, countTrue({ true, false, true, true, false, true, true, true, true, false, true, false, true, false }));
	EXPECT_EQ(8, countTrue({ true, false, true, true, true, true, false, true, true, false, true, false, false, false, false }));
	EXPECT_EQ(6, countTrue({ true, true, false, false, false, false, true, false, true, true, false, true }));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [How Much is True?](https://edabit.com/challenge/L2vdn63Hwe7geoZQj)
Published by [Sneaky Snek](https://edabit.com/user/iENWitxXThu9wWhwz)

arrays language_fundamentals

Create a function which returns the number of `true` values there are in an array.

`countTrue({true, false, false, true, false}) ➞ 2`

`countTrue({false, false, false, false}) ➞ 0`

`countTrue({}) ➞ 0`

Return `0` if given an empty array.

All array items are of the type bool (`true` or `false`).

### Time Complexity:
The time complexity of `flipIntBool` is _O(1)_, or constant time. The function performs a single subtraction operation (or XOR), which completes in constant time regardless of the input value.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires space for the input parameter (`ib`) and the return value (an integer). There is no additional memory allocation that scales with the input size.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:8Sx3rvu0)

</details>
