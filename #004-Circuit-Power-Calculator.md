# 004 Circuit Power Calculator

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/004%20Circuit%20Power%20Calculator.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/004%20Circuit%20Power%20Calculator.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test4.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a function that takes voltage and current and returns the calculated power.
#include "004 Circuit Power Calculator.h"
int circuitPower(int voltage, int current) {
	return voltage * current;
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program004
#define Program004
int circuitPower(int voltage, int current);
#endif Program004
~~~

## Existing test cases

~~~cpp
TEST(test4, circuitPower) {
	EXPECT_EQ(2300, circuitPower(230, 10));
	EXPECT_EQ(9600, circuitPower(480, 20));
	EXPECT_EQ(330, circuitPower(110, 3));
	EXPECT_EQ(3808800, circuitPower(13800, 276));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Power Calculator](https://edabit.com/challenge/a2D3cva6PKrHyqdXC)
Published by [Mubashir Hassan](https://edabit.com/user/T6iBEE2jp7f7iEF2P)

math numbers

Create a function that takes `voltage` and `current` and returns the calculated **power**.

`circuitPower(230, 10) ➞ 2300`

`circuitPower(110, 3) ➞ 330`

`circuitPower(480, 20) ➞ 9600`

* Requires basic calculation of electrical circuits

### Time Complexity
_O(1)_, which is constant time complexity.

The function performs a single multiplication operation and returns the result.
The time taken for this operation does not depend on the size or value of the input; it is constant.

### Space Complexity
_O(1)_, which is constant space complexity.

The function uses a fixed amount of space for the input parameters `voltage` and `current`, and the return value.
No additional memory is allocated dynamically.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczMvpdus_H6bwIbT7EYaD5PJqxsjx4Md2ygU3IMm3WaJTl6LgTpPvUlFU8AvFWZdgp_GkGZeZAH7Ufv37hmBQjdWtP0RoUNlKDP78Zy0MIaHd8eBZ5IwTVy0ZLT0h9xucD9fea_nZDSdi0gT03rBcKO4=w1560-h612-s-no-gm?authuser=4)

</details>
