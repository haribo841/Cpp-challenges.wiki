# 050 Number Even or Odd

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/050%20Number%20Even%20or%20Odd.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/050%20Number%20Even%20or%20Odd.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test50.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a function that takes a number as an argument and returns "even" for even numbers and "odd" for odd numbers.
#include "050 Number Even or Odd.h"
std::string isEvenOrOdd(int num) {
	return num % 2 == 0 ? "even" : "odd";
}
~~~

## Header

~~~cpp
#pragma once
#include <string>
#ifndef Program050
#define Program050
std::string isEvenOrOdd(int num);
#endif Program050
~~~

## Existing test cases

~~~cpp
TEST(test50, isEvenOrOdd) {
	EXPECT_EQ("odd", isEvenOrOdd(3));
	EXPECT_EQ("even", isEvenOrOdd(0));
	EXPECT_EQ("odd", isEvenOrOdd(7));
	EXPECT_EQ("even", isEvenOrOdd(12));
	EXPECT_EQ("even", isEvenOrOdd(6474));
	EXPECT_EQ("odd", isEvenOrOdd(0563));
	EXPECT_EQ("odd", isEvenOrOdd(3));
	EXPECT_EQ("even", isEvenOrOdd(0000001111100000));
	EXPECT_EQ("odd", isEvenOrOdd(301));
	EXPECT_EQ("odd", isEvenOrOdd(-3));
	EXPECT_EQ("even", isEvenOrOdd(-0));
	EXPECT_EQ("odd", isEvenOrOdd(-7));
	EXPECT_EQ("even", isEvenOrOdd(-12));
	EXPECT_EQ("even", isEvenOrOdd(-6474));
	EXPECT_EQ("odd", isEvenOrOdd(-0563));
	EXPECT_EQ("odd", isEvenOrOdd(-3));
	EXPECT_EQ("even", isEvenOrOdd(-0000001111100000));
	EXPECT_EQ("odd", isEvenOrOdd(-301));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Is the Number Even or Odd?](https://edabit.com/challenge/65dsmYkHsenAJ3979)
Published by [Alex Golubov](https://edabit.com/user/2fczN3Aos7Gunvg4k)

conditions math numbers validation

Create a function that takes a number as an argument and returns `"even"` for even numbers and `"odd"` for odd numbers.

`isEvenOrOdd(3) ➞ "odd"`

`isEvenOrOdd(146) ➞ "even"`

`isEvenOrOdd(19) ➞ "odd"`

Dont forget to `return` the result.

Input will always be a valid integer.

Expect negative integers (whole numbers).

Tests are case sensitive (return `"even"` or `"odd"` in lowercase).

### Time Complexity:
The time complexity of this function is _O(1)_. The `%` operator computes the remainder when dividing by 2, _O(1)_. The ternary operator evaluates a condition and returns one of two strings. The evaluation and selection are constant-time operations, _O(1)_.

### Space Complexity:
The time complexity of this function is _O(1)_. No additional memory is used apart from the return string, which is fixed in size ("even" or "odd").
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:QTXq8uxQ)

</details>
