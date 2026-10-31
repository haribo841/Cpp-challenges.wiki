# 024 Hours and Minutes into Seconds

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/024%20Hours%20and%20Minutes%20into%20Seconds.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/024%20Hours%20and%20Minutes%20into%20Seconds.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test24.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Write a function that takes two integers (hours, minutes), converts them to seconds, and adds them.
#include "024 Hours and Minutes into Seconds.h"
int convert(int hours, int minutes) {
	return (hours * 3600) + (minutes * 60);
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program024
#define Program024
int convert(int hours, int minutes);
#endif Program024
~~~

## Existing test cases

~~~cpp
TEST(test24, convert) {
	EXPECT_EQ(3600, convert(1, 0));
	EXPECT_EQ(3780, convert(1, 3));
	EXPECT_EQ(1800, convert(0, 30));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Convert Hours and Minutes into Seconds](https://edabit.com/challenge/PjZCAgDagKBaubYbb)
Published by [Matt](https://edabit.com/user/BkPgkDQGHm66X4Qai)

language_fundamentals math

Write a function that takes two integers (`hours`, `minutes`), converts them to seconds, and adds them.

`convert(1, 3) ➞ 3780`

`convert(2, 0) ➞ 7200`

`convert(0, 0) ➞ 0`

Don't forget to `return` the result.

### Time Complexity:
The time complexity of `convert` is _O(1)_, or constant time. The function performs a fixed number of operations (multiplications and an addition) that do not depend on the values of `hours` or `minutes`.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires space for the input integers `hours` and `minutes`, along with the integer result, which uses a constant amount of memory.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:UN3FerMD)

</details>
