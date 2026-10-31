# 028 Integer is Divisible By Five

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/028%20Integer%20is%20Divisible%20By%20Five.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/028%20Integer%20is%20Divisible%20By%20Five.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test28.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a function that returns true if an integer is evenly divisible by 5, and false otherwise.
#include "028 Integer is Divisible By Five.h"
bool divisibleByFive(int num) {
	return (num % 5) == 0;
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program028
#define Program028
bool divisibleByFive(int num);
#endif Program028
~~~

## Existing test cases

~~~cpp
TEST(test28, divisibleByFive) {
	EXPECT_EQ(false, divisibleByFive(7));
	EXPECT_EQ(true, divisibleByFive(5));
	EXPECT_EQ(true, divisibleByFive(15));
	EXPECT_EQ(false, divisibleByFive(33));
	EXPECT_EQ(false, divisibleByFive(-18));
	EXPECT_EQ(false, divisibleByFive(999));
	EXPECT_EQ(false, divisibleByFive(2));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Check if an Integer is Divisible By Five](https://edabit.com/challenge/uY4YQ6PNrqwZbbLN4)
Published by [Helen Yu](https://edabit.com/user/mNMQvcxKSSvqqMYCH)

math numbers validation

Create a function that returns `true` if an integer is evenly divisible by 5, and `false` otherwise.

`divisibleByFive(5) ➞ true`

`divisibleByFive(-55) ➞ true`

`divisibleByFive(37) ➞ false`

Don't forget to `return` the result.

### Time Complexity:
The time complexity of `divisibleByFive` is _O(1)_, or constant time. The function performs a single modulus operation, which is constant-time and independent of the value of `num`.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires memory for the input integer `num` and the boolean result, both of which use a fixed amount of space.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:9p83xAbL)

</details>
