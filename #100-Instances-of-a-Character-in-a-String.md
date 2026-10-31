# 100 Instances of a Character in a String

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/100%20Instances%20of%20a%20Character%20in%20a%20String.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/100%20Instances%20of%20a%20Character%20in%20a%20String.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test100.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a function that takes a character and a string as arguments and returns the number of times the character is found in the string.
#include "100 Instances of a Character in a String.h"
int charCount(char myChar, std::string str) {
	int count = 0;
	for (char c : str) {
		if (c == myChar) count++;
	}
	return count;
}
~~~

## Header

~~~cpp
#pragma once
#include <string>
#ifndef Program100
#define Program100
int charCount(char myChar, std::string str);
#endif Program100
~~~

## Existing test cases

~~~cpp
TEST(test100, ShouldReturnCorrectCount) {
	EXPECT_EQ(1, charCount('a', "edabit"));
	EXPECT_EQ(4, charCount('b', "big fat bubble"));
	EXPECT_EQ(7, charCount('f', "frank and his friends have offered five foxes for sale"));
	EXPECT_EQ(25, charCount('s', "sssssssssssssssssssssssss"));
}

TEST(test100, ShouldBeCaseSensitive) {
	EXPECT_EQ(1, charCount('c', "Chamber of secrets"));
	EXPECT_EQ(6, charCount('a', "Adam and Eve bit the apple and found a snake"));
}

TEST(test100, ShouldWorkWithDigitsToo) {
	EXPECT_EQ(2, charCount('7', "10795426697"));
}

TEST(test100, ShouldReturnZeroIfLetterDoesNotExist) {
	EXPECT_EQ(0, charCount('x', "edabit"));
}
~~~
