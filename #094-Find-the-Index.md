# 094 Find the Index

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/094%20Find%20the%20Index.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/094%20Find%20the%20Index.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test94.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a function that takes an array and a string as arguments and returns the index of the string.
#include "094 Find the Index.h"
int findIndex(vector<string> arr, string str) {
	auto i = std::find(arr.begin(), arr.end(), str) - arr.begin();
	return i == arr.size() ? -1 : i;
}
~~~

## Header

~~~cpp
#pragma once
#include <string>
#include <vector>
#ifndef Program094
#define Program094
using namespace std;
int findIndex(vector<string> arr, string str);
#endif Program094
~~~

## Existing test cases

~~~cpp
TEST(test94, findIndex) {
	EXPECT_EQ(3, findIndex({ "abc", "ghj", "banana", "grape" }, "grape"));
	EXPECT_EQ(5, findIndex({ "a", "b", "c", "d", "e", "f" }, "f"));
	EXPECT_EQ(1, findIndex({ "hi", "edabit.com", "testcase", "validstring" }, "edabit.com"));
}
~~~
