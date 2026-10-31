# 062 Singular or Plural

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/062%20Singular%20or%20Plural.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/062%20Singular%20or%20Plural.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test62.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a function that takes in a word and determines whether or not it is plural.
//A plural word is one that ends in "s".
#include "062 Singular or Plural.h"
bool isPlural(std::string word) {
	return word[word.length()-1] == 's';
}
~~~

## Header

~~~cpp
#pragma once
#include <string>
#ifndef Program062
#define Program062
bool isPlural(std::string word);
#endif Program062
~~~

## Existing test cases

~~~cpp
TEST(test62, isPlural) {
	EXPECT_EQ(true, isPlural("dudes"));
	EXPECT_EQ(true, isPlural("flowers"));
	EXPECT_EQ(true, isPlural("checks"));
	EXPECT_EQ(true, isPlural("varies"));
	EXPECT_EQ(true, isPlural("efforts"));
	EXPECT_EQ(false, isPlural("mood"));
	EXPECT_EQ(false, isPlural("whiteboard"));
	EXPECT_EQ(false, isPlural("cow"));
	EXPECT_EQ(false, isPlural("word"));
	EXPECT_EQ(false, isPlural("love"));
	EXPECT_EQ(false, isPlural("silly"));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Is the Word Singular or Plural?](https://edabit.com/challenge/9MjoHiQjGNSZ5Rwmd)
Published by [Helen Yu](https://edabit.com/user/mNMQvcxKSSvqqMYCH)

conditions strings validation

Create a function that takes in a word and determines whether or not it is plural. A plural word is one that ends in "s".

`isPlural("changes") ➞ true`

`isPlural("change") ➞ false`

`isPlural("dudes") ➞ true`

`isPlural("magic") ➞ false`

Don't forget to `return` the result.

Remember that return `true` _(boolean)_ is not the same as return `"true"` _(string)_.

This is an oversimplification of the English language. We are ignoring edge cases like "goose" and "geese", "fungus" and "fungi", etc.

### Time Complexity:
The time complexity is _O(1)_. Accessing the last character of a string using index or `word.back()` is a constant-time operation. Checking if the word is empty is also a constant-time operation.

### Space Complexity:
The space complexity is _O(1)_. The function uses a fixed amount of memory for the boolean result. No additional memory is allocated.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:Dm9IivDG)

</details>
