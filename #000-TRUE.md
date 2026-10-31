# 000 True

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/000%20True.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/000%20True.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test0.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
#include "000 True.h"
bool returnTrue() {
	return true;
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program000
#define Program000
	bool returnTrue();
#endif Program000
~~~

## Existing test cases

~~~cpp
TEST(test0, returnTrue) {
	EXPECT_EQ(true, returnTrue());
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [How Edabit Works](https://edabit.com/challenge/NyAFty4To88YCFMij)
Published by [Alex Golubov](https://edabit.com/user/2fczN3Aos7Gunvg4k)

language_fundamentals strings validation

This is an introduction to how challenges on Edabit work. Starter function looks like this:

`bool returnTrue() {}`

All you have to do is type `return true;` between the curly braces `{ }`.

### Time Complexity
_O(1)_, which is constant time complexity.

Constant Execution: The function performs a single operation: returning the boolean value true. This operation takes the same amount of time regardless of any external factors.

### Space Complexity
_O(1)_, which is constant space complexity.

No Additional Memory Usage: The function does not allocate any additional memory or use any data structures. It simply returns a fixed boolean value.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczOgCaqOVVJz23dUzUKMOanZbqloDWgidghNDq-N_KT2SwpuoXk4wh69sBA_8cXdO-NrhNo1aKKwvZAvCNEoMWYaREsfosxxGxc9aqCqFSq4_y9Z55EhfTICS7XF6ivxwaMiYCh4KqLY3n51HDC5bQYO=w1560-h612-s-no-gm?authuser=4)

</details>
