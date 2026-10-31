# 097 Days in a Month

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/097%20Days%20in%20a%20Month.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/097%20Days%20in%20a%20Month.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test97.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a function that takes the month and year (as integers) and returns the number of days in that month.
#include "097 Days in a Month.h"
int days(int month, int year) {
	int lapYear = false;
	if ((year % 4) == 0) {
		if ((year % 100) == 0)
		{
			if ((year % 400) == 0) {
				lapYear = true;
			}
			else {
				lapYear = false;
			}
		}
		else {
			lapYear = true;
		}
	}
	else {
		lapYear = false;
	}
	if (month == 2) {
		if (lapYear) {
			return 29;
		}
		else {
			return 28;
		}
	}
	else if (month == 4 || month == 6 || month == 9 || month == 11) {
		return 30;
	}
	else {
		return 31;
	}
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program097
#define Program097
int days(int month, int year);
#endif Program097
~~~

## Existing test cases

~~~cpp
TEST(test97, days) {
	EXPECT_EQ(31, days(1, 2018));
	EXPECT_EQ(28, days(2, 2018));
	EXPECT_EQ(31, days(3, 2018));
	EXPECT_EQ(30, days(4, 2018));
	EXPECT_EQ(31, days(5, 2018));
	EXPECT_EQ(30, days(6, 2018));
	EXPECT_EQ(31, days(7, 2018));
	EXPECT_EQ(31, days(8, 2018));
	EXPECT_EQ(30, days(9, 2018));
	EXPECT_EQ(31, days(10, 2018));
	EXPECT_EQ(30, days(11, 2018));
	EXPECT_EQ(31, days(12, 2018));
	EXPECT_EQ(29, days(2, 2004));  // Leap year
	EXPECT_EQ(28, days(2, 1800));  // Not a leap year
	EXPECT_EQ(29, days(2, 1600));  // Leap year
}
~~~
