# 096 Word Count

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/096%20Word%20Count.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/096%20Word%20Count.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test96.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a function that takes a string and returns the word count.
//The string will be a sentence.
#include "096 Word Count.h"
int countWords(std::string str) {
	int n = str.length();
    if (n == 0) {
        return 0;
    }
    int wordCount = 0;
    int state = 0; // Initial state is OUT

    // Traverse all characters of the input string
    for (int i = 0; i < n; i++) {
        // Check for backslash and single quote first
        if (str[i] == '\\' || str[i] == '\'') {
            i++; // Skip next character (after backslash)
            continue;
        }

        // If the current character is a word character
        if (isalnum(str[i])) {
            // If previous state was OUT, increment word count and change state to IN
            if (state == 0) {
                wordCount++;
                state = 1;
            }
        }
        // If the current character is not a word character
        else {
            // Change state to OUT
            state = 0;
        }
    }

    return wordCount;
}
~~~

## Header

~~~cpp
#pragma once
#include <string>
#include <iostream>
#include <cstring>
#ifndef Program096
#define Program096
int countWords(std::string str);
#endif Program096
~~~

## Existing test cases

~~~cpp
TEST(test96, countWords) {
	EXPECT_EQ(3, countWords("It's high noon"));
	EXPECT_EQ(4, countWords("Is this easy mode"));
	EXPECT_EQ(5, countWords("What an easy task, right"));
	EXPECT_EQ(4, countWords("This is a test"));
	EXPECT_EQ(6, countWords("Just an example here move along"));
	EXPECT_EQ(4, countWords("How are you today?"));
}
~~~
