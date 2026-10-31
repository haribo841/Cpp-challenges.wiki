# 025 Buggy Code

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/025%20Buggy%20Code.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/025%20Buggy%20Code.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test25.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
////Emmy has written a function that returns a greeting to users.
//However, she's in love with Mubashir, and would like to greet him slightly differently.
//She added a special case in her function, but she made a mistake.
//Can you help her?
#include "025 Buggy Code.h"
std::string greeting(std::string name)
{
    if (name == "Mubashir") {
        return "Hello, my Love!";
    }
    return "Hello, " + name + "!";
}
~~~

## Header

~~~cpp
#pragma once
#include <string>
#ifndef Program025
#define Program025
std::string greeting(std::string name);
#endif Program025
~~~

## Existing test cases

~~~cpp
TEST(test25, greeting) {
	EXPECT_EQ("Hello, Matt!", greeting("Matt"));
	EXPECT_EQ("Hello, Helen!", greeting("Helen"));
	EXPECT_EQ("Hello, my Love!", greeting("Mubashir"));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Buggy Code (Part 1)](https://edabit.com/challenge/fQp4JGfGhvEY5DTdb)
Published by [Mubashir Hassan](https://edabit.com/user/T6iBEE2jp7f7iEF2P)

bugs language_fundamentals

Fix the code in the code tab to pass this challenge (only syntax errors). Look at the examples below to get an idea of what the function should do.

`cubes(3) ➞ 27`

`cubes(5) ➞ 125`

`cubes(10) ➞ 1000`

**READ EVERY WORD CAREFULLY, CHARACTER BY CHARACTER!**

Don't overthink this challenge; it's not supposed to be hard.

### Time Complexity:
The time complexity of `cubes` is _O(1)_, or constant time. The function performs a fixed number of multiplications (3 in this case) regardless of the value of `a`.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires space for the integer `a` and the integer result, which uses a constant amount of memory.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:BcRqHwAR)

</details>
