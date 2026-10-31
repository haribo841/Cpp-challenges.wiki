# 013 Convert Hours into Seconds

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/013%20Convert%20Hours%20into%20Seconds.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/013%20Convert%20Hours%20into%20Seconds.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test13.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Write a function that converts hours into seconds.
#include "013 Convert Hours into Seconds.h"
int howManySeconds(int hours) {
	return hours * 60 * 60;
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program013
#define Program013
int howManySeconds(int hours);
#endif Program013
~~~

## Existing test cases

~~~cpp
TEST(test13, howManySeconds) {
	EXPECT_EQ(7200, howManySeconds(2));
	EXPECT_EQ(36000, howManySeconds(10));
	EXPECT_EQ(86400, howManySeconds(24));
	EXPECT_EQ(129600, howManySeconds(36));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Convert Hours into Seconds](https://edabit.com/challenge/y9Jhs33vdts5GPMW7)
Published by [Matt](https://edabit.com/user/BkPgkDQGHm66X4Qai)

language_fundamentals math numbers

Write a function that converts hours into seconds.

`howManySeconds(2) ➞ 7200`

`howManySeconds(10) ➞ 36000`

`howManySeconds(24) ➞ 86400`

60 seconds in a minute, 60 minutes in an hour

Don't forget to return the result.

### Time Complexity:
The time complexity of the howManySeconds function is  _O(1)_.
Converting hours into seconds simply involves multiplying the number of hours by 3600 (the number of seconds in an hour). Multiplication is a constant-time operation, so the time complexity does not depend on the size of the input.

### Space Complexity:
The space complexity is also _O(1)_. The function only needs to store the input hours and the result of the multiplication, both of which require a constant amount of space.

![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:hx1lrDhc)

</details>
