# 069 String Operation

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/069%20String%20Operation.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/069%20String%20Operation.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test69.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a function that takes two numbers and a mathematical operator and returns the result.
#include "069 String Operation.h"
int calculate(int num1, int num2, char op) {
	switch (op)
	{
	case '+':
		return num1 + num2;
	case '-':
		return num1 - num2;
	case '*':
		return num1 * num2;
	case '/':
		return num1 / num2;
	case '%':
		return num1 % num2;
	}
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program069
#define Program069
int calculate(int num1, int num2, char op);
#endif Program069
~~~

## Existing test cases

~~~cpp
TEST(test69, calculate) {
	EXPECT_EQ(-76, calculate(24, 100, '-'));
	EXPECT_EQ(-50, calculate(-20, -30, '+'));
	EXPECT_EQ(300, calculate(1500, 5, '/'));
	EXPECT_EQ(114, calculate(38, 3, '*'));
	EXPECT_EQ(4, calculate(49, 5, '%'));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Calculate Using String Operation](https://edabit.com/challenge/LfHnaciZjtjy2oSRY)
Published by [Mubashir Hassan](https://edabit.com/user/T6iBEE2jp7f7iEF2P)

algebra math strings

Create a function that takes two numbers and a mathematical operator and returns the result.

`calculate(4, 9, '+') ➞ 13`

`calculate(12, 5, '-') ➞ 7`

`calculate(6, 3, '*') ➞ 18`

`calculate(25, 5, '/') ➞ 5`

`calculate(14, 3, '%') ➞ 2`

Numbers can be negative.

The only operations used are those in the examples above.

### Time Complexity:
The time complexity of this function is _O(1)_. Addition, subtraction, multiplication, division, and modulus all operate in _O(1)_ time.
These operations involve a constant number of steps regardless of the input size. The `switch` statement performs a constant number of comparisons. The time complexity of evaluating the `switch` is also _O(1)_.

### Space Complexity:
The time complexity of this function is _O(1)_. The function uses no extra memory apart from a constant amount of space for internal computations and input variables.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:8eBKx0CP)

</details>
