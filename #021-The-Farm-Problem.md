# 021 The Farm Problem

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/021%20The%20Farm%20Problem.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/021%20The%20Farm%20Problem.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test21.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//In this challenge, a farmer is asking you to tell him how many legs can be counted among all his animals.
//The farmer breeds three species:
//chickens = 2 legs
//cows = 4 legs
//pigs = 4 legs
//The farmer has counted his animals and he gives you a subtotal for each species.
//You have to implement a function that returns the total number of legs of all the animals.
#include "021 The Farm Problem.h"
int animals(int chickens, int cows, int pigs) {
	return (chickens << 1) + (cows << 2) + pigs * 4;
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program021
#define Program021
int animals(int chickens, int cows, int pigs);
#endif Program021
~~~

## Existing test cases

~~~cpp
TEST(test21, animals) {
	EXPECT_EQ(50, animals(5, 2, 8));
	EXPECT_EQ(50, animals(3, 4, 7));
	EXPECT_EQ(22, animals(1, 2, 3));
	EXPECT_EQ(34, animals(3, 5, 2));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [The Farm Problem](https://edabit.com/challenge/aADAoRtkbZWEKw9Ap)
Published by [Helen Yu](https://edabit.com/user/mNMQvcxKSSvqqMYCH)

algorithms language_fundamentals math

In this challenge, a farmer is asking you to tell him how many legs can be counted among all his animals. The farmer breeds three species:

* `chickens` = 2 legs
* `cows` = 4 legs
* `pigs` = 4 legs

The farmer has counted his animals and he gives you a subtotal for each species. You have to implement a function that returns the **total number of legs** of all the animals.

`animals(2, 3, 5) ➞ 36`

`animals(1, 2, 3) ➞ 22`

`animals(5, 2, 8) ➞ 50`

Don't forget to `return` the result.

The order of animals passed is `animals(chickens, cows, pigs)`.

Remember that the farmer wants to know the total number of legs and not the total number of animals.

### Time Complexity:
The time complexity of `animals` is _O(1)_, or constant time. The function performs a fixed number of operations (multiplications and additions), regardless of the values of `chickens`, `cows`, and `pigs`.

### Space Complexity:
The space complexity is also _O(1)_, as the function only requires space for the input integers `chickens`, `cows`, `pigs`, and the final integer result. This memory usage remains constant, regardless of input values.

![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:7lNcrY2I)

</details>
