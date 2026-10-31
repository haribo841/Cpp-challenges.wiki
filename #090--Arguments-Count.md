# 090 Arguments Count

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/090%20Arguments%20Count.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/090%20Arguments%20Count.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test90.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a method that returns the number of arguments it was called with.
#include "090 Arguments Count.h"
template<typename... Args>
int NumArgs(Args... args) {
    return sizeof...(args);
}
~~~

## Header

~~~cpp
#pragma once
#include <vector>
#ifndef Program090
#define Program090
int countTrue(std::vector<bool> arr);
#endif Program090
~~~

## Existing test cases

~~~cpp
TEST(test90, Test1) {
	EXPECT_EQ(1, NumArgs("tt"));
}

TEST(test90, Test2) {
	EXPECT_EQ(3, NumArgs("lama", "tiger", 6));
}

TEST(test90, Test3) {
	EXPECT_EQ(1, NumArgs("love"));
}

TEST(test90, Test4) {
	EXPECT_EQ(3, NumArgs(1, 3, 3));
}

TEST(test90, Test5) {
	EXPECT_EQ(3, NumArgs(std::vector<int>{1}, 3, "ygg"));
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

[WIP]

</details>
