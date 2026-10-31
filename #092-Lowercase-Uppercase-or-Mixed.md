# 092 Lowercase, Uppercase or Mixed

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/092%20Lowercase%2C%20Uppercase%20or%20Mixed.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/092%20Lowercase%2C%20Uppercase%20or%20Mixed.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test92.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a function which returns "upper" if all the letters in a word are uppercase, "lower" if lowercase and "mixed" for any mix of the two.
#include "092 Lowercase, Uppercase or Mixed.h"
std::string getCase(std::string str) {
	bool upper = false;
	bool lower = false;
	for (char c : str)
	{
		if (isupper(c))
			upper = true;
		else if (islower(c))
			lower = true;
	}
	if (upper && lower)
		return "mixed";
	else if (upper)
		return "upper";
	else
		return "lower";
}
~~~

## Header

~~~cpp
#pragma once
#include <string>
#ifndef Program092
#define Program092
std::string getCase(std::string str);
#endif Program092
~~~

## Existing test cases

~~~cpp
TEST(test92, getCase) {
	EXPECT_EQ("lower", getCase("whisper..."));
	EXPECT_EQ("upper", getCase("SHOUT!"));
	EXPECT_EQ("mixed", getCase("Indoor Voice"));
	EXPECT_EQ("mixed", getCase("324324Indoor66453546Voice434"));
	EXPECT_EQ("upper", getCase("!!!!SHOUT!!!!"));
	EXPECT_EQ("lower", getCase("......313whisper2131232..."));
}
~~~
