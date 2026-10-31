# 012 Flip the Boolean

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/012%20Flip%20the%20Boolean.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/012%20Flip%20the%20Boolean.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test12.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
#include "012 Flip the Boolean.h"
bool reverse(bool boolean) {
	return !boolean;
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program012
#define Program012
bool reverse(bool boolean);
#endif Program012
~~~

## Existing test cases

~~~cpp
TEST(test12, reverse) {
	EXPECT_EQ(false, reverse(true));
	EXPECT_EQ(true, reverse(false));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Flip the Boolean](https://edabit.com/challenge/hd5o7BEDPvduGhzD7)
Published by [Helen Yu](https://edabit.com/user/2QziknsznNeMPRh3g)

conditions language_fundamentals logic

Create a function that reverses a boolean value.

`reverse(true) ➞ false`

`reverse(false) ➞ true`

Don't forget to return the result.

### Time Complexity:
The time complexity of the reverse function is  _O(1)_.
This is because reversing a boolean value is a simple operation that involves flipping the value (either from true to false or from false to true). This can be done in constant time, regardless of the input.

### Space Complexity:
The space complexity is also _O(1)_ because the function only needs a single unit of space to store the input boolean value and return the result. No additional memory is required, other than a few bits for the input and output.

![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:znzFCfhS)

</details>
