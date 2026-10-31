# 003 Next Number from the Integer Passed

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/003%20Next%20Number%20from%20the%20Integer%20Passed.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/003%20Next%20Number%20from%20the%20Integer%20Passed.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test3.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a function that takes a number as an argument, increments the number by +1 and returns the result.
#include "003 Next Number from the Integer Passed.h"
int addition(int a) {
	return ++a;
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program003
#define Program003
int addition(int a);
#endif Program003
~~~

## Existing test cases

~~~cpp
TEST(test3, addition) {
	EXPECT_EQ(3, addition(2));
	EXPECT_EQ(-8, addition(-9));
	EXPECT_EQ(1, addition(0));
	EXPECT_EQ(1000, addition(999));
	EXPECT_EQ(74, addition(73));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Return the Next Number from the Integer Passed](https://edabit.com/challenge/QgCMMMyMmckvHbfKv)
Published by [username](https://edabit.com/user/sutFYfmbnfeZ43eh6)

algebra math numbers

Create a function that takes a number as an argument, add one to the number, and return the result.

`addition(0) ➞ 1`

`addition(9) ➞ 10`

`addition(-3) ➞ -2`

* Don't forget to `return` the result.

### Time Complexity
_O(1)_, which is constant time complexity.

The function performs a single addition operation and returns the result.
The time taken for this operation does not depend on the size or value of the input; it is constant.

### Space Complexity
_O(1)_, which is constant space complexity.

The function uses a fixed amount of space for the input parameter `a` and the return value.
No additional memory is allocated dynamically.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczPTN3geMbOYZbx6uZWifSdYUv-Ue6Eaxr1BII1m3Jm9PrIq0Z_48RFtjotyb12m2sxYTFnxyrFH27ngUGHx2_2FMxc0VrEzjXLxNW16hhspUvZNScY406qLkSVpHVNQHg8HTdd2UFqPyVO3IpcmSZEq=w1560-h612-s-no-gm?authuser=4)

</details>
