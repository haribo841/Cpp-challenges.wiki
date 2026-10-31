# 101 Buggy Code4

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/101%20Buggy%20Code4.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/101%20Buggy%20Code4.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test101.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
////Fix the code in the code tab to pass this challenge (only syntax errors)
#include "101 Buggy Code4.h"
int cubes(int a) {
	return a * a * a;
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program101
#define Program101
int cubes(int a);
#endif Program101
~~~

## Existing test cases

~~~cpp
TEST(test101, cubes) {
	EXPECT_EQ(8, cubes(2));
	EXPECT_EQ(27, cubes(3));
	EXPECT_EQ(64, cubes(4));
	EXPECT_EQ(125, cubes(5));
	EXPECT_EQ(1000, cubes(10));
}
~~~
