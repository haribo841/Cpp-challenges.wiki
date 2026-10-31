# 023 First Element in an Array

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/023%20First%20Element%20in%20an%20Array.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/023%20First%20Element%20in%20an%20Array.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test23.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a function that takes a vector containing only numbers and return the first element.
#include "023 First Element in an Array.h"
int getFirstValue(std::vector<int> arr) {
    // Directly check if the vector is empty using pointer logic
    return (arr.data() == nullptr || arr.data() == arr.data() + arr.size()) ? -1 : *arr.data();
}
~~~

## Header

~~~cpp
#pragma once
#include <vector>
#ifndef Program023
#define Program023
int getFirstValue(std::vector<int> arr);
#endif Program023
~~~

## Existing test cases

~~~cpp
TEST(test23, getFirstValue) {
	EXPECT_EQ(1, getFirstValue({1, 2, 3}));
	EXPECT_EQ(80, getFirstValue({ 80, 5, 100 }));
	EXPECT_EQ(-500, getFirstValue({ -500, 0, 50 }));
	EXPECT_EQ(75675, getFirstValue({ 75675, 5, 100 }));
	EXPECT_EQ(-52320, getFirstValue({ -52320, 0, 50 }));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Return the First Element in an Array](https://edabit.com/challenge/c9gEA53X9ND3M6J26)
Published by [iamissam](https://edabit.com/user/yXyKtHG37yBQBzCPP)

arrays language_fundamentals

Create a function that takes a vector containing only numbers and return the first element.

`getFirstValue({1, 2, 3}) ➞ 1`

`getFirstValue({80, 5, 100}) ➞ 80`

`getFirstValue({-500, 0, 50}) ➞ -500`

The first element in an array always has an index of 0.

### Time Complexity:
The time complexity of `getFirstValue` is _O(1)_, or constant time. Accessing an element in a vector by index is a constant-time operation, regardless of the vector's size.

### Space Complexity:
The space complexity is also _O(1)_. The function does not require any additional memory that scales with the size of the input vector. Only the input vector reference and the integer to hold the first element's value are needed, which uses a fixed amount of memory.

![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:k2hembut)
Own implementation
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:C6axTkEv)
Direct check if the vector is empty using pointer logic
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:kdrslzNc)

</details>
