# 093 Number to Dashes

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/093%20Number%20to%20Dashes.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/093%20Number%20to%20Dashes.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test93.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a function that takes a number (from 1 - 60) and returns a corresponding string of hyphens.
#include "093 Number to Dashes.h"
std::string Go(int num) {
    std::vector<int> myvector;
    for (size_t i = 0; i < num; i++)
    {
        myvector.push_back('-');
    }
	return std::string(myvector.begin(), myvector.end());
}
~~~

## Header

~~~cpp
#pragma once
#include <string>
#include <vector>
#ifndef Program093
#define Program093
std::string Go(int num);
#endif Program093
~~~

## Existing test cases

~~~cpp
TEST(test93, Go) {
	EXPECT_EQ("-", Go(1));
	EXPECT_EQ("--", Go(2));
	EXPECT_EQ("---", Go(3));
	EXPECT_EQ("----", Go(4));
	EXPECT_EQ("-----", Go(5));
	EXPECT_EQ("------", Go(6));
}
~~~
