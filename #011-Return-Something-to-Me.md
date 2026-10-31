# 011 Return Something to Me

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/011%20Return%20Something%20to%20Me.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/011%20Return%20Something%20to%20Me.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test11.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Write a function that returns the string "something" joined with a space " " and the given argument a.
#include <string>
#include "011 Return Something to Me.h"
std::string giveMeSomething(std::string a) {
	return "something " + a;
}
~~~

## Header

~~~cpp
#include <string>
#pragma once
#ifndef Program011
#define Program011
std::string giveMeSomething(std::string a);
#endif Program011
~~~

## Existing test cases

~~~cpp
TEST(test11, giveMeSomething) {
	EXPECT_EQ("something a", giveMeSomething("a"));
	EXPECT_EQ("something is cooking", giveMeSomething("is cooking"));
	EXPECT_EQ("something  is cooking", giveMeSomething(" is cooking"));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Return Something to Me!](https://edabit.com/challenge/gDyxBf28LeK6Krq5G)
Published by [Caleb Miller‮](https://edabit.com/user/2QziknsznNeMPRh3g)

language_fundamentals strings

Write a function that returns the string "something" joined with a space " " and the given argument a.

`giveMeSomething("is better than nothing") ➞ "something is better than nothing"`

`giveMeSomething("Bob Jane") ➞ "something Bob Jane"`

`giveMeSomething("something") ➞ "something something"`

Assume an input is given.

### Time Complexity:
_O(𝑛 )_, where 𝑛 is the length of the input string a.

The function concatenates two strings: a constant string "something " and the input string a.

The time complexity of concatenating two strings of lengths 𝑚 and 𝑛 is 𝑂(𝑚+𝑛).
In this case, since "something " is a constant string of length 10, the time complexity simplifies to 𝑂(𝑚+𝑛), where 𝑛 is the length of the input string a.

### Space Complexity:
_O(𝑛 )_, where 𝑛 is the length of the input string a.

The function creates a new string that is the concatenation of "something " and the input string a.

The new string's length is 10+𝑛, which is proportional to the length of the input string a.

![flowchart](https://diagrams.helpful.dev/d/d:kbrTAlaT)

Concatenation using the `+` operator in simple cases is optimized by the compiler and can use allocated memory more efficiently, but in this case `append` was faster, perhaps because it is in a situation where the target string already has allocated memory, since it minimizes memory allocation operations. `stringstream` was the slowest, so it is better to avoid it in critical sections that require high performance.

</details>
