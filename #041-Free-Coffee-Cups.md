# 041 Free Coffee Cups

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/041%20Free%20Coffee%20Cups.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/041%20Free%20Coffee%20Cups.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test41.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//For each of the 6 coffee cups I buy, I get a 7th cup free.
//In total, I get 7 cups.
//Create a function that takes n cups bought and return as an integer the total number of cups I would get.
#include "041 Free Coffee Cups.h"
int totalCups(int n) {
	return n + (n / 6);
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program041
#define Program041
int totalCups(int n);
#endif Program041
~~~

## Existing test cases

~~~cpp
TEST(test41, totalCups) {
	EXPECT_EQ(7, totalCups(6));
	EXPECT_EQ(3, totalCups(3));
	EXPECT_EQ(8, totalCups(7));
	EXPECT_EQ(14, totalCups(12));
	EXPECT_EQ(248, totalCups(213));
	EXPECT_EQ(18, totalCups(16));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Free Coffee Cups](https://edabit.com/challenge/GzA39okcsyJEawkqe)
Published by [Matt](https://edabit.com/user/BkPgkDQGHm66X4Qai)

algorithms logic math numbers

For each of the 6 coffee cups I buy, I get a 7th cup free. In total, I get 7 cups. Create a function that takes `n` cups bought and return as an integer the total number of cups I would get.

`totalCups(6) ➞ 7`

`totalCups(12) ➞ 14`

`totalCups(213) ➞ 248`

Number of cups I bought + number of cups I got for free.

Only valid inputs will be given.

### Time Complexity:
The time complexity of this function is _O(1)_. The function involves simple arithmetic operations, which are constant time.

### Space Complexity:
The time complexity of this function is _O(1)_. No additional memory is used apart from the variables required for the calculation.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:5xL6FDWs)

</details>
