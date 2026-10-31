# 054 Max Min Difference

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/054%20Max%20Min%20Difference.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/054%20Max%20Min%20Difference.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test54.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Given an array of integers, return the difference between the largest and smallest integers in the array.
#include "054 Max Min Difference.h"
int difference(std::vector<int> nums) {
	int min = nums[0];
	int max = min;
	for (auto& i : nums)
	{
		if (i < min)min = i;
		else if (i > max)max = i;
	}
	return max - min;
}
~~~

## Header

~~~cpp
#pragma once
#include <vector>
#ifndef Program054
#define Program054
int difference(std::vector<int> nums);
#endif Program054
~~~

## Existing test cases

~~~cpp
TEST(test54, difference) {
	EXPECT_EQ(24, difference(std::vector<int>{ -9, -8, 6, -9, 15, 6 }));
	EXPECT_EQ(23, difference(std::vector<int>{ -5, 6, 18, 4, 16, -2 }));
	EXPECT_EQ(29, difference(std::vector<int>{ -2, 20, -9, -9, -2, -7 }));
	EXPECT_EQ(24, difference(std::vector<int>{ 4, -2, 11, -9, 15, 2 }));
	EXPECT_EQ(25, difference(std::vector<int>{ 15, 10, 3, -6, 6, 19 }));
	EXPECT_EQ(20, difference(std::vector<int>{ 1, 7, 18, -1, -2, 9 }));
	EXPECT_EQ(17, difference(std::vector<int>{ 5, 1, -9, 7, -8, -10 }));
	EXPECT_EQ(27, difference(std::vector<int>{ -4, 17, -4, 20, -7, 0 }));
	EXPECT_EQ(14, difference(std::vector<int>{ -2, 11, 11, -3, -3, -3 }));
	EXPECT_EQ(19, difference(std::vector<int>{ 1, 15, 14, 20, 10, 6 }));
	EXPECT_EQ(15, difference(std::vector<int>{ 4, 17, 12, 2, 10, 2 }));
	EXPECT_EQ(23, difference(std::vector<int>{ -3, 3, 20, 10, 0, 17 }));
	EXPECT_EQ(23, difference(std::vector<int>{ -3, 6, 20, 9, 6, 7 }));
	EXPECT_EQ(25, difference(std::vector<int>{ 16, 15, 1, 18, -7, -3 }));
	EXPECT_EQ(13, difference(std::vector<int>{ -7, 4, -4, -3, -8, -9 }));
	EXPECT_EQ(10, difference(std::vector<int>{ 15, 8, 17, 18, 10, 10 }));
	EXPECT_EQ(30, difference(std::vector<int>{ -3, 20, 16, 8, 18, -10 }));
	EXPECT_EQ(17, difference(std::vector<int>{ 6, 18, 9, 1, 3, 1 }));
	EXPECT_EQ(30, difference(std::vector<int>{ 20, 18, -2, -10, -10, 17 }));
	EXPECT_EQ(28, difference(std::vector<int>{ 18, 20, -7, -4, -2, -8 }));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Max Min Difference](https://edabit.com/challenge/mFJKAPqMic4hGqjE7)
Published by [NoisNette](https://edabit.com/user/eMuCpJ2spXWkJjWNz)

arrays math numbers

Given an array of integers, return the _difference_ between the largest and smallest integers in the array.

```
difference([10, 15, 20, 2, 10, 6]) ➞ 18
# 20 - 2 = 18
```

```
difference([-3, 4, -9, -1, -2, 15]) ➞ 24
# 15 - (-9) = 24
```

`difference([4, 17, 12, 2, 10, 2]) ➞ 15`

### Time Complexity:
The time complexity is _O(n)_. Finding max and min values: The function iterates over the array once, performing constant-time comparisons for each element. For an array of size 𝑛, this takes _O(n)_.

### Space Complexity:
The time complexity is _O(1)_. The function uses a constant amount of extra space for `max_val` and `min_val`. No additional memory is allocated that depends on the input size.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:wTHsC2v0)

</details>
