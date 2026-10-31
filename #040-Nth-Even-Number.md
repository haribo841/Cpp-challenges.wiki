# 040 Nth Even Number

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/040%20Nth%20Even%20Number.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/040%20Nth%20Even%20Number.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test40.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a function that takes a number n and returns the nth even number beginning with 0 as the first.
#include "040 Nth Even Number.h"
int nthEven(int n) {
    return (n - 1) * 2;
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program040
#define Program040
int nthEven(int n);
#endif Program040
~~~

## Existing test cases

~~~cpp
TEST(test40, nthEven) {
	EXPECT_EQ(0, nthEven(1));
	EXPECT_EQ(2, nthEven(2));
	EXPECT_EQ(4, nthEven(3));
	EXPECT_EQ(198, nthEven(100));
	EXPECT_EQ(2597466, nthEven(1298734));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Nth Even Number](https://edabit.com/challenge/J2AZTNAWGv2aDe92b)
Published by [Mubashir Hassan](https://edabit.com/user/T6iBEE2jp7f7iEF2P)

language_fundamentals math numbers

Create a function that takes a number n and returns the nth even number beginning with 0 as the first.

```
nthEven(1) ➞ 0
// 0 is first even number
```

```
nthEven(2) ➞ 2
// 2 is second even number
```

`nthEven(100) ➞ 198`

### Time Complexity:
The time complexity of this function is _O(1)_. The calculation (𝑛−1)×2 involves constant-time arithmetic operations.

### Space Complexity:
The time complexity of this function is _O(1)_. The function uses no additional memory beyond a few variables for calculations.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:DJbQYzys)

_O(n)_ Time Complexity
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:LDd5wlWR)

</details>
