# 047 Return Negative

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/047%20Return%20Negative.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/047%20Return%20Negative.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test47.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a function that takes a number as an argument and returns negative of that number.
//Return negative numbers without any change.
#include "047 Return Negative.h"
int returnNegative(int n) {
	return n < 0 ? n : -n;
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program047
#define Program047
int returnNegative(int n);
#endif Program047
~~~

## Existing test cases

~~~cpp
TEST(test47, returnNegative) {
	EXPECT_EQ(-4, returnNegative(4));
	EXPECT_EQ(-15, returnNegative(15));
	EXPECT_EQ(-4, returnNegative(-4));
	EXPECT_EQ(-42, returnNegative(42));
	EXPECT_EQ(-9, returnNegative(-9));
	EXPECT_EQ(0, returnNegative(0));
	EXPECT_EQ(-1, returnNegative(1));
	EXPECT_EQ(-1, returnNegative(-1));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Return Negative](https://edabit.com/challenge/CK8njiYG875azaPZh)
Published by [Mubashir Hassan](https://edabit.com/user/T6iBEE2jp7f7iEF2P)

language_fundamentals logic numbers

Create a function that takes a number as an argument and returns negative of that number. Return negative numbers without any change.

`returnNegative(4) ➞ -4`

`returnNegative(15) ➞ -15`

`returnNegative(-4) ➞ -4`

`returnNegative(0) ➞ 0`

### Time Complexity:
The time complexity of this function is _O(1)_. The conditional statement `n > 0` is a single comparison, which takes _O(1)_. Depending on the condition, the function either negates 𝑛 or directly returns it. Both operations take _O(1)_.

### Space Complexity:
The time complexity of this function is _O(1)_. The function uses no additional memory except for the input and output values.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:UZXka6fI)

</details>
