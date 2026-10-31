# 045 Compare Strings by Count of Characters

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/045%20Compare%20Strings%20by%20Count%20of%20Characters.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/045%20Compare%20Strings%20by%20Count%20of%20Characters.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test45.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a function that takes two strings as arguments and return either true or false depending on whether the
//total number of characters in the first string is equal to the total number of characters in the second string.
#include "045 Compare Strings by Count of Characters.h"
bool comp(std::string str1, std::string str2) {
    int count1 = 0; // Counter for the first string
    int count2 = 0; // Counter for the second string

    // Manually count characters in the first string
    for (char c : str1) {
        count1++;
    }

    // Manually count characters in the second string
    for (char c : str2) {
        count2++;
    }

    // Compare the counts
    return count1 == count2;
}
~~~

## Header

~~~cpp
#pragma once
#include <string>
#ifndef Program045
#define Program045
bool comp(std::string str1, std::string str2);
#endif Program045
~~~

## Existing test cases

~~~cpp
TEST(test45, comp) {
	EXPECT_EQ(true, comp("AB", "CD"));
	EXPECT_EQ(false, comp("ABC", "DE"));
	EXPECT_EQ(false, comp("hello", "edabit"));
	EXPECT_EQ(true, comp("meow", "woof"));;
	EXPECT_EQ(false, comp("jrnvjrnnt", "cvjknfjvmfvnfjn"));
	EXPECT_EQ(false, comp("jkvnjrt", "krnf"));
	EXPECT_EQ(true, comp("Facebook", "Snapchat"));;
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Compare Strings by Count of Characters](https://edabit.com/challenge/XqRSzmXMuZNrqsLt9)
Published by [Helen Yu](https://edabit.com/user/mNMQvcxKSSvqqMYCH)

conditions strings validation

Create a function that takes two strings as arguments and return either `true` or `false` depending on whether the total number of characters in the first string is equal to the total number of characters in the second string.

`comp("AB", "CD") ➞ true`

`comp("ABC", "DE") ➞ false`

`comp("hello", "edabit") ➞ false`

Don't forget to `return` the result.

### Time Complexity:
The time complexity of this function is _O(1)_. The `std::string::size()` & `std::string::length()` functions retrieves the length of a string in constant time _O(1)_, as the size is stored as a property within the string object.
Comparing two integers is also  _O(1)_. Counting Characters in manual approach: The loop over `str1` iterates through each character in the string. If the length of `str1` is 𝑛, this takes  _O(n)_. Similarly, the loop over `str2` iterates through each character in the string. If the length of `str2` is
𝑚, this takes  _O(m)_. Comparing two integers (the counts) is _O(1)_.

### Space Complexity:
The time complexity of this function is _O(1)_. The function does not allocate any additional memory beyond the input strings. The size comparison is performed using existing properties of the strings.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:m6qlTd2M)

</details>
