# 019 Perimeter of a Rectangle

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/019%20Perimeter%20of%20a%20Rectangle.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/019%20Perimeter%20of%20a%20Rectangle.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test19.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a function that takes length and width and finds the perimeter of a rectangle.
#include "019 Perimeter of a Rectangle.h"
int findPerimeter(int length, int width) {
	return 2 * length + 2 * width;
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program019
#define Program019
int findPerimeter(int length, int width);
#endif Program019
~~~

## Existing test cases

~~~cpp
TEST(test19, findPerimeter) {
	EXPECT_EQ(26, findPerimeter(6, 7));
	EXPECT_EQ(60, findPerimeter(20, 10));
	EXPECT_EQ(22, findPerimeter(2, 9));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Find the Perimeter of a Rectangle](https://edabit.com/challenge/yCs49ppiH3WwsaxBe)
Published by [Alon](https://edabit.com/user/Q69qbJ2JtmQFkMXqz)

geometry language_fundamentals math numbers

Create a function that takes `length` and `width` and finds the perimeter of a rectangle.

`findPerimeter(6, 7) ➞ 26`

`findPerimeter(20, 10) ➞ 60`

`findPerimeter(2, 9) ➞ 22`

Don't forget to `return` the result.

### Time Complexity:
The time complexity of `findPerimeter` is _O(1)_, or constant time. This is because the function only performs only a fixed number of operations (an addition and two multiplications) that do not depend on the values of `length` and `width`.

### Space Complexity:
The space complexity is also _O(1)_. The function only needs space for the input values length and width and the integer result, all of which use a constant amount of memory.

![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:POYdItfL)

</details>
