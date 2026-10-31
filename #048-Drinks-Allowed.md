# 048 Drinks Allowed

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/048%20Drinks%20Allowed.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/048%20Drinks%20Allowed.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test48.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//A bartender is writing a simple program to determine whether he should serve drinks to someone.
//He only serves drinks to people 18 and older and when he's not on break.
//Given the person's age, and whether break time is in session, create a function which returns whether he should serve drinks.
#include "048 Drinks Allowed.h"
bool shouldServeDrinks(int age, bool onBreak) {
	return age > 17 && !onBreak;
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program048
#define Program048
bool shouldServeDrinks(int age, bool onBreak);
#endif Program048
~~~

## Existing test cases

~~~cpp
TEST(test48, shouldServeDrinks) {
	EXPECT_EQ(false, shouldServeDrinks(17, true));
	EXPECT_EQ(false, shouldServeDrinks(30, true));
	EXPECT_EQ(true, shouldServeDrinks(24, false));
	EXPECT_EQ(true, shouldServeDrinks(18, false));
	EXPECT_EQ(false, shouldServeDrinks(3, false));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Drinks Allowed?](https://edabit.com/challenge/Cf8Ta3KiTe2MkSMom)
Published by [Mubashir Hassan](https://edabit.com/user/T6iBEE2jp7f7iEF2P)

conditions language_fundamentals logic validation

A bartender is writing a simple program to determine whether he should serve drinks to someone. He only serves drinks to people **18 and older** and when **he's not on break**.

Given the person's age, and whether break time is in session, create a function which returns whether he should serve drinks.

`shouldServeDrinks(17, true) ➞ false`

`shouldServeDrinks(19, false) ➞ true`

`shouldServeDrinks(30, true) ➞ false`

Return `true` or `false`.

Some countries have a slightly higher drinking age, but for the purposes of this challenge, it will be **18**.

### Time Complexity:
The time complexity of this function is _O(1)_. Each operation (comparison and negation) is _O(1)_.

### Space Complexity:
The time complexity of this function is _O(1)_. The function uses no additional memory apart from the input values and the return value.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:K39NsYwS)

</details>
