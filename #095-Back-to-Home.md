# 095 Back to Home

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/095%20Back%20to%20Home.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/095%20Back%20to%20Home.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test95.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//You have started your journey from home.
//Given a string of directions (N=North, W=West, S=South, E=East), you will walk for one minute in each direction.
//Determine whether a set of directions will lead you back to the starting position or not.
#include "095 Back to Home.h"
bool backToHome(std::string directions) {
	int x = 0;
	int y = 0;
	for (char c : directions) {
		if (c == 'N') y++;
		else if (c == 'S') y--;
		else if (c == 'E') x++;
		else if (c == 'W') x--;
	}
	return x == 0 && y == 0;
}
~~~

## Header

~~~cpp
#pragma once
#include <string>
#ifndef Program095
#define Program095
bool backToHome(std::string directions);
#endif Program095
~~~

## Existing test cases

~~~cpp
TEST(test95, backToHome) {
	EXPECT_EQ(false, backToHome("NNNN"));
	EXPECT_EQ(true, backToHome("NENESSWW"));
	EXPECT_EQ(false, backToHome("NEESSW"));
	EXPECT_EQ(false, backToHome("EEWE"));
	EXPECT_EQ(true, backToHome("NNSSEEEWWWEW"));
}
~~~
