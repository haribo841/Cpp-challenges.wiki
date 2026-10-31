# 091 Yen to USD

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/091%20Yen%20to%20USD.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/091%20Yen%20to%20USD.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test91.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a function that can turn JPY (Japanese yen) to USD (American dollar).
#include "091 Yen to USD.h"
double yenToUsd(int yen) {
	double result = yen / 107.5;
	result = std::round(result * 100.0) / 100.0;
	return result;
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program091
#define Program091
#include <cmath>
double yenToUsd(int yen);
#endif Program091
~~~

## Existing test cases

~~~cpp
TEST(test91, yenToUsd) {
	EXPECT_DOUBLE_EQ(0.01, yenToUsd(1));
	EXPECT_DOUBLE_EQ(4.65, yenToUsd(500));
	EXPECT_DOUBLE_EQ(6.04, yenToUsd(649));
	EXPECT_DOUBLE_EQ(9.3, yenToUsd(1000));
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Convert Yen to USD](https://edabit.com/challenge/kBvwrrAq5aEeYaAGw)
Published by [Mubashir Hassan](https://edabit.com/user/T6iBEE2jp7f7iEF2P)

math numbers

Create a function that can turn JPY (Japanese yen) to USD (American dollar).

`yenToUsd(1) ➞ 0.01`

`yenToUsd(500) ➞ 4.65`

`yenToUsd(649) ➞ 6.04`

Each JPY to USD conversion is JPY / 107.5

Numbers can be negative.

Round the result to two decimal places.

### Time Complexity:
The time complexity of this function is _O(1)_. Addition, subtraction, multiplication, division, and modulus all operate in _O(1)_ time.
These operations involve a constant number of steps regardless of the input size. The `switch` statement performs a constant number of comparisons. The time complexity of evaluating the `switch` is also _O(1)_.

### Space Complexity:
The time complexity of this function is _O(1)_. The function uses no extra memory apart from a constant amount of space for internal computations and input variables.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:8eBKx0CP)

</details>
