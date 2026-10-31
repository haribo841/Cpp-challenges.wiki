# 005 Convert Age to Days

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/005%20Convert%20Age%20to%20Days.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/005%20Convert%20Age%20to%20Days.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test5.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a function that takes the age in years and returns the age in days.
#include "005 Convert Age to Days.h"
int calc_age(int age) {
	return age * 365;
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program005
#define Program005
int calc_age(int age);
#endif Program005
~~~

## Existing test cases

~~~cpp
TEST(test5, calc_age) {
	EXPECT_EQ(3650, calc_age(10));
	EXPECT_EQ(0, calc_age(0));
	EXPECT_EQ(26645, calc_age(73));
	EXPECT_EQ(20440, calc_age(56));
	EXPECT_EQ(6570, calc_age(18));
	EXPECT_EQ(7665, calc_age(21));
	EXPECT_EQ(23725, calc_age(65));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Convert Age to Days](https://edabit.com/challenge/nkkKguC5TgWnBiMLA)
Published by [MattDESTROYER](https://edabit.com/user/qvCppNAZjAkNdBSu6)

algebra algorithms math

Create a function that takes the age in years and returns the age in days.

`CalcAge(65) ➞ 23725`

`CalcAge(0) ➞ 0`

`CalcAge(20) ➞ 7300`

Notes
* Use 365 days as the length of a year for this challenge.
* Ignore leap years and days between last birthday and now.
* Expect only positive integer inputs.

### Time Complexity
_O(1)_, which is constant time complexity.

The function performs a single multiplication operation and returns the result.
The time taken for this operation does not depend on the size or value of the input; it is constant.

### Space Complexity
_O(1)_, which is constant space complexity.

The function uses a fixed amount of space for the input parameter `age` and the return value.
No additional memory is allocated dynamically.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczPwKL2_O9Qg6ZEE6pxCHJgxdC9BAppVMn0iPOXTLThrGIZWMIBXPn2PfHeILQlx6Mq8cIVQuFVV4shPa3CmpwS9CEoZEbR6BmX6jex-hqnvF4lqqN3CWCNrD38HhIxDvBuY6zu9x3FXrpX123EH6a4q=w1560-h612-s-no-gm?authuser=4)

</details>
