# 099 Hurdle Jump

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/099%20Hurdle%20Jump.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/099%20Hurdle%20Jump.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test99.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a function that takes an array of hurdle heights and a jumper's jump height, and determine whether or not the hurdler can clear all the hurdles.
//A hurdler can clear a hurdle if their jump height is greater than or equal to the hurdle height.
#include "099 Hurdle Jump.h"
bool hurdleJump(std::vector<int> hurdles, int jumpHeight) {
    if (hurdles.empty()) {
        // Decide what the behavior should be when there are no hurdles.
        // For example, you might consider it a win (true) or a loss (false).
        return true; // or return false;
    }
    return *std::max_element(hurdles.begin(), hurdles.end()) <= jumpHeight;
}
~~~

## Header

~~~cpp
#pragma once
#include <vector>
#include <algorithm>
#ifndef Program099
#define Program099
bool hurdleJump(std::vector<int> hurdles, int jumpHeight);
#endif Program099
~~~

## Existing test cases

~~~cpp
TEST(test99, hurdleJump) {
	EXPECT_EQ(true, hurdleJump({ 1, 2, 3, 4, 5 }, 5));
	EXPECT_EQ(false, hurdleJump({ 5, 5, 3, 4, 5 }, 3));
	EXPECT_EQ(true, hurdleJump({ 5, 4, 5, 6 }, 10));
	EXPECT_EQ(false, hurdleJump({ 1, 2, 1 }, 1));
	EXPECT_EQ(true, hurdleJump({ 3, 3, 3 }, 4));
	EXPECT_EQ(false, hurdleJump({ 4, 4 }, 3));
	EXPECT_EQ(true, hurdleJump({}, 4));
}
~~~
