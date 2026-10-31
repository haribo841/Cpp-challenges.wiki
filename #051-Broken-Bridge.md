# 051 Broken Bridge

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/051%20Broken%20Bridge.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/051%20Broken%20Bridge.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test51.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a function which validates whether a bridge is safe to walk on (i.e. has no gaps in it to fall through).
#include "051 Broken Bridge.h"
bool isSafeBridge(std::string s) {
	for (char c : s)
	{
		if (c == ' ') return false;
	}
	return true;
}
~~~

## Header

~~~cpp
#pragma once
#include <string>
#ifndef Program051
#define Program051
bool isSafeBridge(std::string s);
#endif Program051
~~~

## Existing test cases

~~~cpp
TEST(test51, isSafeBridge) {
	EXPECT_EQ(true, isSafeBridge("####"));
	EXPECT_EQ(false, isSafeBridge("## ####"));
	EXPECT_EQ(true, isSafeBridge("#"));
	EXPECT_EQ(false, isSafeBridge("# #"));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Broken Bridge](https://edabit.com/challenge/udrQ2ckXP9cXNXiSk)
Published by [corelif](https://edabit.com/user/PWJq8oJNMEhwRGD4M)

language_fundamentals strings validation

Create a function which validates whether a bridge is safe to walk on (i.e. has no gaps in it to fall through).

`isSafeBridge("####") ➞ true`

`isSafeBridge("## ####") ➞ false`

`isSafeBridge("#") ➞ true`

You can expect the bridge's ends connecting it to its surrounding.

### Time Complexity:
The time complexity of this function is _O(n)_. The function iterates through each character in the string exactly once to check for spaces. If the string has 𝑛 characters, the loop takes _O(n)_.

### Space Complexity:
The time complexity of this function is _O(1)_. No additional memory is allocated; the function uses a single loop variable. The input string is not copied or modified.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:PTu6LKpI)

</details>
