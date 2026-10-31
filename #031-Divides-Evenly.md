# 031 Divides Evenly

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/031%20Divides%20Evenly.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/031%20Divides%20Evenly.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test31.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Given two integers, a and b, return true if a can be divided evenly by b.
//Return false otherwise.
#include "031 Divides Evenly.h"
bool dividesEvenly(int a, int b) {
	return a % b == 0;
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program031
#define Program031
bool dividesEvenly(int a, int b);
#endif Program031
~~~

## Existing test cases

~~~cpp
TEST(test31, dividesEvenly) {
	EXPECT_EQ(true, dividesEvenly(98, 7));
	EXPECT_EQ(false, dividesEvenly(87, 49));
	EXPECT_EQ(false, dividesEvenly(34, 14));
	EXPECT_EQ(true, dividesEvenly(78, 6));
	EXPECT_EQ(false, dividesEvenly(30, 4));
	EXPECT_EQ(false, dividesEvenly(87, 73));
	EXPECT_EQ(false, dividesEvenly(74, 7));
	EXPECT_EQ(true, dividesEvenly(87, 29));
	EXPECT_EQ(true, dividesEvenly(48, 24));
	EXPECT_EQ(false, dividesEvenly(99, 20));
	EXPECT_EQ(true, dividesEvenly(98, 49));
	EXPECT_EQ(false, dividesEvenly(100, 6));
	EXPECT_EQ(true, dividesEvenly(64, 4));
	EXPECT_EQ(true, dividesEvenly(70, 35));
	EXPECT_EQ(true, dividesEvenly(38, 38));
	EXPECT_EQ(false, dividesEvenly(29, 3));
	EXPECT_EQ(false, dividesEvenly(20, 8));
	EXPECT_EQ(false, dividesEvenly(66, 50));
	EXPECT_EQ(true, dividesEvenly(95, 1));
	EXPECT_EQ(true, dividesEvenly(58, 2));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Divides Evenly](https://edabit.com/challenge/EdWGFAXhHTjwE2uAg)
Published by [Matt](https://edabit.com/user/BkPgkDQGHm66X4Qai)

math numbers validation

Given two integers, `a` and `b`, return `true` if `a` can be divided evenly by `b`. Return `false` otherwise.

```
dividesEvenly(98, 7) ➞ true
// 98/7 = 14
```

```
dividesEvenly(85, 4) ➞ false
// 85/4 = 21.25
```

`a` will always be greater than or equal to `b`.

### Time Complexity:
The time complexity of `dividesEvenly` is _O(1)_. The function performs a single modulus operation, which is a constant-time operation that does not depend on the values of `a` and `b`.

### Space Complexity:
The space complexity is also _O(1)_. The function requires space for the input integers `a` and `b` and the boolean result, all of which occupy a constant amount of memory.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:gmPJmHby)

</details>
