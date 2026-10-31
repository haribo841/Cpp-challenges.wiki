# 029 Correct the Mistakes

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/029%20Correct%20the%20Mistakes.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/029%20Correct%20the%20Mistakes.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test29.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Fix the code in the code tab to pass this challenge (only syntax errors).
#include "029 Correct the Mistakes.h"
int squaed(int a) {
	return a * a;
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program029
#define Program029
int squaed(int a);
#endif Program029
~~~

## Existing test cases

~~~cpp
TEST(test29, squaed) {
	EXPECT_EQ(100, squaed(10));
	EXPECT_EQ(4761, squaed(69));
	EXPECT_EQ(443556, squaed(666));
	EXPECT_EQ(441, squaed(-21));
	EXPECT_EQ(441, squaed(21));;
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Correct the Mistakes](https://edabit.com/challenge/uJSWmsoY79Y5cuzxa)
Published by [CppPythonDude](https://edabit.com/user/jP583n9XgXk2phWwr)

algebra bugs language_fundamentals

Fix the code in the code tab to pass this challenge (only syntax errors). Look at the examples below to get an idea of what the function should do.

`squared(5) ➞ 25`

`squared(9) ➞ 81`

`squared(100) ➞ 10000`

**READ EVERY WORD CAREFULLY, CHARACTER BY CHARACTER!**

Don't overthink this challenge; it's not supposed to be hard.

### Time Complexity:
The time complexity of `squared` is _O(1)_, or constant time. The function performs a single multiplication operation, which does not depend on the value of `a`.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires space for the integer input `a` and the integer result, both of which use a constant amount of memory.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:B0wVMkyX)

</details>
