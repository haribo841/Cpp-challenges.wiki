# 038 Buggy Code 2

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/038%20Buggy%20Code%202.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/038%20Buggy%20Code%202.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test38.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Mubashir created an infinite loop!
//Help him by fixing the code to pass this challenge.
#include "038 Buggy Code 2.h"
std::vector<int> printArray(int n) {
    std::vector<int> newArray;

    for (int i = 1; i <= n; i++) {
        newArray.push_back(i);
    }

    return newArray;
}
~~~

## Header

~~~cpp
#pragma once
#include <vector>
#ifndef Program038
#define Program038
std::vector<int> printArray(int n);
#endif Program038
~~~

## Existing test cases

~~~cpp
TEST(test38, printArray) {
	EXPECT_EQ((std::vector<int>{1}), printArray(1));
	EXPECT_EQ((std::vector<int>{1, 2}), printArray(2));
	EXPECT_EQ((std::vector<int>{1, 2, 3}), printArray(3));
	EXPECT_EQ((std::vector<int>{1, 2, 3, 4}), printArray(4));
	EXPECT_EQ((std::vector<int>{1, 2, 3, 4, 5}), printArray(5));
	EXPECT_EQ((std::vector<int>{1, 2, 3, 4, 5, 6}), printArray(6));
	EXPECT_EQ((std::vector<int>{1, 2, 3, 4, 5, 6, 7}), printArray(7));
	EXPECT_EQ((std::vector<int>{1, 2, 3, 4, 5, 6, 7, 8}), printArray(8));
	EXPECT_EQ((std::vector<int>{1, 2, 3, 4, 5, 6, 7, 8, 9}), printArray(9));
	EXPECT_EQ((std::vector<int>{1, 2, 3, 4, 5, 6, 7, 8, 9, 10}), printArray(10));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Buggy Code (Part 5)](https://edabit.com/challenge/xrxtu8H8pGig8FLLX)
Published by [Mubashir Hassan](https://edabit.com/user/T6iBEE2jp7f7iEF2P)

bugs data_structures loops numbers

**Mubashir** created an infinite loop! Help him by fixing the code in the code tab to pass this challenge. Look at the examples below to get an idea of what the function should do.

`printArray(1) ➞ [1]`

`printArray(3) ➞ [1, 2, 3]`

`printArray(6) ➞ [1, 2, 3, 4, 5, 6]`

**READ EVERY WORD CAREFULLY, CHARACTER BY CHARACTER!**

Don't overthink this challenge; it's not supposed to be hard.

### Time Complexity:
The `for` loop iterates `n` times, pushing each integer from `1` to `n` into the `newArray` vector.
Each `push_back` operation on the vector is amortized **O(1)** time, so the total time for `n` insertions is **O(n)**.
Thus, the **time complexity is O(n)**.

### Space Complexity:
The function uses a vector `newArray` to store `n` integers, where each integer requires a constant amount of space.
Therefore, the **space complexity is also O(n)**, as it requires space proportional to the number of elements `n` in the output vector.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:Lx9tnIQh)

</details>
