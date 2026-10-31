# 066 Smallest Number in an Array

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/066%20Smallest%20Number%20in%20an%20Array.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/066%20Smallest%20Number%20in%20an%20Array.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test66.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a function that takes an array of numbers and returns the smallest number in the set.
#include "066 Smallest Number in an Array.h"
int findSmallestNum(int arr[], int length) {
	int smallest = arr[0];
	for (int i = 1; i < length; i++)
	{
		if (arr[i]< smallest)
		{
			smallest = arr[i];
		}
	}
	return smallest;
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program066
#define Program066
int findSmallestNum(int arr[], int length);
#endif Program066
~~~

## Existing test cases

~~~cpp
TEST(test66, findSmallestNum) {
	int arr1[] = { 34, 15, 88, 2 };
	int arr2[] = { 34, -345, -1, 100 };
	int arr3[] = { -76, 345, 1, 0 };
	int arr4[] = { 7, 7, 7 };
	int arr5[] = { 4, 6, 1, 3, 4, 5, 5, 1 };
	int arr6[] = { -4, -6, -8, -1 };
	int arr7[] = { 54, 76, 23, 54 };
	int arr8[] = { 100 };
	int arr9[] = { 0, 1, 2, 3, 4, 5 };

	EXPECT_EQ(2, findSmallestNum(arr1, 4));
	EXPECT_EQ(-345, findSmallestNum(arr2, 4));
	EXPECT_EQ(-76, findSmallestNum(arr3, 4));
	EXPECT_EQ(7, findSmallestNum(arr4, 3));
	EXPECT_EQ(1, findSmallestNum(arr5, 8));
	EXPECT_EQ(-8, findSmallestNum(arr6, 4));
	EXPECT_EQ(23, findSmallestNum(arr7, 4));
	EXPECT_EQ(100, findSmallestNum(arr8, 1));
	EXPECT_EQ(0, findSmallestNum(arr9, 6));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Find the Smallest Number in an Array](https://edabit.com/challenge/S7yE3rfHuQJKwKStc)
Published by [Alex Golubov](https://edabit.com/user/2fczN3Aos7Gunvg4k)

arrays loops numbers sorting

Create a function that takes an array of numbers and returns the smallest number in the set.

`findSmallestNum([34, 15, 88, 2]) ➞ 2`

`findSmallestNum([34, -345, -1, 100]) ➞ -345`

`findSmallestNum([7, 7, 7]) ➞ 7`

Test cases contain only positive and negative numbers.

### Time Complexity:
The loop iterates through the array once, making the time complexity _O(n)_, where 𝑛 is the size of the array.

### Space Complexity:
Only a single integer variable smallest is used, so the space complexity is _O(1)_.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:HSFnB9u9)

</details>
