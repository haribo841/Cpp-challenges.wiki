# 061 Last Element in an Array

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/061%20Last%20Element%20in%20an%20Array.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/061%20Last%20Element%20in%20an%20Array.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test61.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a function that accepts an array of numbers and returns the last number in the array.
#include "061 Last Element in an Array.h"
int getLastItem(int arr[], int length) {
	return arr[--length];
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program061
#define Program061
int getLastItem(int arr[], int length);
#endif Program061
~~~

## Existing test cases

~~~cpp
TEST(test61, getLastItem) {
	int arr1[] = { 1, 2, 3 };
	int arr2[] = { 1, 2, 3, 56, 87, 23, 65, 45 };
	int arr3[] = { 1 };
	int arr4[] = { 0 };
	int arr5[] = { -1, 3, 4, -45, -10 };

	EXPECT_EQ(3, getLastItem(arr1, 3));
	EXPECT_EQ(45, getLastItem(arr2, 8));
	EXPECT_EQ(1, getLastItem(arr3, 1));
	EXPECT_EQ(0, getLastItem(arr4, 1));
	EXPECT_EQ(-10, getLastItem(arr5, 5));
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Return the Last Element in an Array](https://edabit.com/challenge/4GZcWTiv2GPA9NfcP)
Published by [Alex Golubov](https://edabit.com/user/2fczN3Aos7Gunvg4k)

arrays language_fundamentals validation

Create a function that accepts an array of numbers and returns the last number in the array.

`getLastItem([1, 2, 3], 3) ➞ 3`

`getLastItem([0], 1) ➞ 0`

`getLastItem([-1, -3], 2) ➞ -3`

Don't forget to `return` the result.

### Time Complexity:
The time complexity is _O(1)_. Accessing an array element by index is an _O(1)_ operation. No loops or recursion are involved.

### Space Complexity:
The space complexity is _O(1)_. The function uses a fixed amount of memory for parameters and the return value. No additional memory is allocated.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:iR7lqPlk)

</details>
