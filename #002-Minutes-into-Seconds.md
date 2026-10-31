# 002 Minutes into Seconds

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/002%20Minutes%20into%20Seconds.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/002%20Minutes%20into%20Seconds.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test2.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Write a function that takes an integer minutes and converts it to seconds.
#include "002 Minutes into Seconds.h"
int convert(int minutes) {
	return minutes*60;
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program002
#define Program002
int convert(int minutes);
#endif Program002
~~~

## Existing test cases

~~~cpp
TEST(test2, convert) {
	EXPECT_EQ(360, convert(6));
	EXPECT_EQ(240, convert(4));
	EXPECT_EQ(480, convert(8));
	EXPECT_EQ(3600, convert(60));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Convert Minutes into Seconds](https://edabit.com/challenge/MtNAJmJZ49i5Xf3AW)
Published by [Matt](https://edabit.com/user/BkPgkDQGHm66X4Qai)

language_fundamentals math numbers

Write a function that takes an integer `minutes` and converts it to seconds.

`convert(5) ➞ 300`

`convert(3) ➞ 180`

`convert(2) ➞ 120`

* Don't forget to `return` the result.

### Time Complexity
_O(1)_, which is constant time complexity.

The function performs a single multiplication operation and returns the result.
The time taken for this operation does not depend on the size of the input; it is constant.

### Space Complexity
_O(1)_, which is constant space complexity.

The function uses a fixed amount of space for the input parameter `minutes` and the return value.
No additional memory is allocated dynamically.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczNxcgBoSOM1_F_Wg5kuByBys61jfC18exKwGYs31lZaoSq5j8ypfMi199mS_e3pbkpHpg0yzs5uE7apIGEXu72LzHOueYwoNUGkexeKBg6LJ4OWdIkixKt7c7EHuDht8sM9XUlOSgaZsmPj3nors6Gz=w1560-h612-s-no-gm?authuser=4)

</details>
