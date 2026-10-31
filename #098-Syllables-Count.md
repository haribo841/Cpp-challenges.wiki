# 098 Syllables Count

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/098%20Syllables%20Count.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/098%20Syllables%20Count.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test98.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a function that counts the number of syllables a word has.
//Each syllable is separated with a dash -.
#include "098 Syllables Count.h"
int numberSyllables(std::string word) {
	int count = 1;
	for (char c : word) {
		if (c == '-') count++;
	}
	return count;
}
~~~

## Header

~~~cpp
#pragma once
#include <string>
#ifndef Program098
#define Program098
int numberSyllables(std::string word);
#endif Program098
~~~

## Existing test cases

~~~cpp
TEST(test98, numberSyllables) {
	EXPECT_EQ(2, numberSyllables("buf-fet"));
	EXPECT_EQ(3, numberSyllables("beau-ti-ful"));
	EXPECT_EQ(4, numberSyllables("mon-u-men-tal"));
	EXPECT_EQ(6, numberSyllables("on-o-mat-o-poe-ia"));
	EXPECT_EQ(3, numberSyllables("o-ver-ly"));
	EXPECT_EQ(2, numberSyllables("pas-try"));
	EXPECT_EQ(2, numberSyllables("flu-id"));
	EXPECT_EQ(3, numberSyllables("syl-la-ble"));
}
~~~
