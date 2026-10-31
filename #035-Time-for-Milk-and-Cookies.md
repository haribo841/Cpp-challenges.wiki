# 035 Time for Milk and Cookies

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/035%20Time%20for%20Milk%20and%20Cookies.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/035%20Time%20for%20Milk%20and%20Cookies.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test35.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Christmas Eve is almost upon us, so naturally we need to prepare some milk and cookies for Santa!
//Create a function that accepts a (year, month, day) of date and returns true if it's Christmas Eve (December 24th) and false otherwise.
//Keep in mind that month of Date is 0 based, meaning December is the 11th month while January is 0.
#include "035 Time for Milk and Cookies.h"
bool timeForMilkAndCookies(int year, int month, int day) {
	return month == 11 && day == 24;
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program035
#define Program035
bool timeForMilkAndCookies(int year, int month, int day);
#endif Program035
~~~

## Existing test cases

~~~cpp
TEST(test35, timeForMilkAndCookies) {
	EXPECT_EQ(true, timeForMilkAndCookies(2013, 11, 24));
	EXPECT_EQ(false, timeForMilkAndCookies(2013, 0, 23));
	EXPECT_EQ(true, timeForMilkAndCookies(3000, 11, 24));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Is it Time for Milk and Cookies?](https://edabit.com/challenge/2XSQ56rSm47oH8fyF)
Published by [Alex Golubov](https://edabit.com/user/2fczN3Aos7Gunvg4k)

dates validation

Christmas Eve is almost upon us, so naturally we need to prepare some milk and cookies for Santa! Create a function that accepts a `(year, month, day)` of date and returns `true` if it's Christmas Eve (December 24th) and `false` otherwise. Keep in mind that `month` of Date is 0 based, meaning December is the 11th month while January is 0.

`timeForMilkAndCookies(2013, 11, 24) ➞ true`

`timeForMilkAndCookies(2013, 0, 23) ➞ false`

`timeForMilkAndCookies(3000, 11, 24) ➞ true`

Dates in C++ are zero based.

### Time Complexity:
The time complexity of `timeForMilkAndCookies` is _O(1)_, or constant time, because it only involves two comparisons (one for the month and one for the day), which do not depend on the values of `year`, `month`, or `day`.

### Space Complexity:
The space complexity is also _O(1)_, as the function only uses a fixed amount of memory to store the input parameters (`year`, `month`, `day`) and the boolean result.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:cumLbwXW)

</details>
