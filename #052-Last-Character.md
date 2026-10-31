# 052 Last Character

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/052%20Last%20Character.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/052%20Last%20Character.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test52.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a function that takes a string (a random name).
//If the last character of the name is an "n", return true, otherwise return false.
#include "052 Last Character.h"
bool isLastCharacterN(std::string word) {
	return word[word.length() - 1] == 'n';
}
~~~

## Header

~~~cpp
#pragma once
#include <string>
#ifndef Program052
#define Program052
bool isLastCharacterN(std::string word);
#endif Program052
~~~

## Existing test cases

~~~cpp
TEST(test52, isLastCharacterN) {
	EXPECT_EQ(true, isLastCharacterN("Aiden"));
	EXPECT_EQ(false, isLastCharacterN("Roxy"));
	EXPECT_EQ(false, isLastCharacterN("Bert"));
	EXPECT_EQ(true, isLastCharacterN("Dean"));
	EXPECT_EQ(true, isLastCharacterN("Ian"));
	EXPECT_EQ(true, isLastCharacterN("Brian"));
	EXPECT_EQ(false, isLastCharacterN("Daniel"));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Is the Last Character an "N"?](https://edabit.com/challenge/X6bdx2N7rHorgHXe4)
Published by [Matteo Matt](https://edabit.com/user/5ob62R4M4Ris4Yweg)

conditions regex strings validation

Create a function that takes a string (a random name). If the last character of the name is an "n", return `true`, otherwise return `false`.

`isLastCharacterN("Aiden") ➞ true`

`isLastCharacterN("Piet") ➞ false`

`isLastCharacterN("Bert") ➞ false`

`isLastCharacterN("Dean") ➞ true`

The last character is always lowercase. The function must return a boolean value ( i.e. `true` or `false`).

### Time Complexity:
The `word.length()` function computes the length of the string in _O(1)_, as the length is stored internally in the `std::string` class.
Accessing the character at position `word.length() - 1` is done in _O(1)_. Comparing the character to `'n'` is a constant time operation, _O(1)_.
The `.back()` method accesses the last character in constant time, _O(1)_ (**x5 slower**).

### Space Complexity:
The time complexity of this function is _O(1)_. The function does not use any additional memory beyond a constant amount for the comparison.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:l6P7FNPA)

</details>
