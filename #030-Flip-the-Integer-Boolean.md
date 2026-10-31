# 030 Flip the int Boolean

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/030%20Flip%20the%20int%20Boolean.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/030%20Flip%20the%20int%20Boolean.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test30.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//An int boolean is same as a normal boolean, just 1 = true and 0 = false.
//Make a function that returns an int boolean opposite of an int boolean given (flip the int boolean).
#include "030 Flip the int Boolean.h"
int flipIntBool(int baseIntBoolean) {
	return 1-baseIntBoolean;
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program030
#define Program030
int flipIntBool(int baseIntBoolean);
#endif Program030
~~~

## Existing test cases

~~~cpp
TEST(test30, flipIntBool) {
	EXPECT_EQ(1, reverse(0));
	EXPECT_EQ(0, reverse(1));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Flip the int Boolean](https://edabit.com/challenge/iJ4qKHdCXMtfwM5z4)
Published by [CppPythonDude](https://edabit.com/user/jP583n9XgXk2phWwr)

conditions language_fundamentals logic validation

An int boolean is same as a normal boolean, just 1 = `true` and 0 = `false`. Make a function that returns an int boolean opposite of an int boolean given (flip the int boolean).

`flipIntBool(1) ➞ 0`

`flipIntBool(0) ➞ 1`

### Time Complexity:
The time complexity of `flipIntBool` is _O(1)_, or constant time, since it involves only a single subtraction operation, which is independent of the value of `baseIntBoolean`.

### Space Complexity:
The space complexity is also _O(1)_. The function requires space only for the input integer `baseIntBoolean` and the integer result, both of which occupy a constant amount of memory.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:rmBjVgos)

</details>
