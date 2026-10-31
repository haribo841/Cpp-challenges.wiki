# 063 Add, Subtract, Multiply or Divide

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/063%20Add%2C%20Subtract%2C%20Multiply%20or%20Divide.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/063%20Add%2C%20Subtract%2C%20Multiply%20or%20Divide.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test63.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Write a function that takes two numbers and returns if they should be added, subtracted, multiplied or divided to get 24.
//If none of the operations can give 24, return "Invalid".
#include "063 Add, Subtract, Multiply or Divide.h"
std::string operation(int num1, int num2) {
	if (num1 + num2 == 24)
	{
		return "added";
	}
	else if (num1 - num2 == 24)
	{
		return "subtracted";
	}
	else if (num1 / num2 == 24)
	{
		return "divided";
	}
	else if (num1 * num2 == 24)
	{
		return "multiplied";
	}
	else
		return "Invalid";
}
~~~

## Header

~~~cpp
#pragma once
#include <string>
#ifndef Program063
#define Program063
std::string operation(int num1, int num2);
#endif Program063
~~~

## Existing test cases

~~~cpp
TEST(test63, operation) {
	EXPECT_EQ("added", operation(12, 12));
	EXPECT_EQ("subtracted", operation(100, 76));
	EXPECT_EQ("multiplied", operation(6, 4));
	EXPECT_EQ("divided", operation(528, 22));
	EXPECT_EQ("Invalid", operation(10, 12));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Add, Subtract, Multiply or Divide?](https://edabit.com/challenge/xL5xcGcZcZY8srSzz)
Published by [Matt](https://edabit.com/user/BkPgkDQGHm66X4Qai)

math numbers

Write a function that takes two numbers and returns if they should be added, subtracted, multiplied or divided to get 24. If none of the operations can give 24, return `"Invalid"`.

`operation(15, 9) ➞ "added"`

`operation(26, 2) ➞ "subtracted"`

`operation(11, 11) ➞ "Invalid"`

Only integers are used as test input.

Numbers should be added, subtracted, divided or multiplied in the order they appear in the parameters.

The function should return either `"added"`, `"subtracted"`, `"divided"`, `"multiplied"` or `"Invalid"`.

### Time Complexity:
The time complexity is _O(1)_. Each operation (addition, subtraction, multiplication, division) is _O(1)_. The function performs a constant number of operations (4 comparisons, at most). Using a `switch` statement for this problem is not straightforward because the conditions involve comparisons, and `switch` in C++ only supports constant expressions or values (e.g., integers, characters). Precalculating values to use switch and/or enum and especially map (either unordered or ordered, but that second one would be overkill) would be slower than just if-elses.

### Space Complexity:
The space complexity is _O(1)_. The function uses a fixed amount of memory for inputs and the return value. No additional memory is allocated.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:9zNDcz1s)

</details>
