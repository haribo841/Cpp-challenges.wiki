# 067 Largest Number in an Array

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/067%20Largest%20Number%20in%20an%20Array.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/067%20Largest%20Number%20in%20an%20Array.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test67.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a function that takes an array of numbers. Return the largest number in the array.
#include "067 Largest Number in an Array.h"
int findLargestNum(int arr[], int length) {
	int largest = 0;
	for (int i = 0; i < length; i++)
	{
		if (arr[i] > largest)
		{
			largest = arr[i];
		}
	}
	return largest;
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program067
#define Program067
int findLargestNum(int arr[], int length);
#endif Program067
~~~

## Existing test cases

~~~cpp
TEST(test67, findLargestNum) {
	int arr1[] = { 4, 5, 1, 3 };
	int arr2[] = { 13, 27, 18, 26 };
	int arr3[] = { 32, 35, 37, 39 };
	int arr4[] = { 1000, 1001, 857, 1 };
	int arr5[] = { 27364, 837363, 736736, 73635 };
	int arr6[] = { 30, 2, 40, 3 };
	int arr7[] = { 0, 1, 0, 0, -1 };

	EXPECT_EQ(5, findLargestNum(arr1, 4));
	EXPECT_EQ(27, findLargestNum(arr2, 4));
	EXPECT_EQ(39, findLargestNum(arr3, 4));
	EXPECT_EQ(1001, findLargestNum(arr4, 4));
	EXPECT_EQ(837363, findLargestNum(arr5, 4));
	EXPECT_EQ(40, findLargestNum(arr6, 4));
	EXPECT_EQ(1, findLargestNum(arr7, 5));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Find the Largest Number in an Array](https://edabit.com/challenge/XkuhSLuuoknJPK3yr)
Published by [Alex Golubov](https://edabit.com/user/2fczN3Aos7Gunvg4k)

arrays loops numbers sorting

Create a function that takes an array of numbers. Return the largest number in the array.

`findLargestNum([4, 5, 1, 3]) ➞ 5`

`findLargestNum([300, 200, 600, 150]) ➞ 600`

`findLargestNum([1000, 1001, 857, 1]) ➞ 1001`

Expect either a positive number or zero (there are no negative numbers).

### Time Complexity:
The time complexity of this function is _O(n)_. The function iterates through the array exactly once, performing a comparison operation for each element.

### Space Complexity:
The time complexity of this function is _O(1)_. The function uses a single variable largest for computation. No additional data structures are used.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:w3zASgSs)

</details>
