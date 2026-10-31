# 042 Concatenate First and Last Name into One String

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/042%20Concatenate%20First%20and%20Last%20Name%20into%20One%20String.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/042%20Concatenate%20First%20and%20Last%20Name%20into%20One%20String.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test42.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Given two strings, firstName and lastName, return a single string in the format "last, first".
#include "042 Concatenate First and Last Name into One String.h"
std::string concatName(std::string firstName, std::string lastName) {
    size_t firstNameLen = firstName.size();
    size_t lastNameLen = lastName.size();
    size_t totalSize = lastNameLen + 2 + firstNameLen; // ", " adds 2 chars

    // Dynamically allocate memory for the result
    char* buffer = new char[totalSize + 1]; // +1 for null terminator

    // Copy lastName to buffer
    std::memcpy(buffer, lastName.c_str(), lastNameLen);

    // Add ", "
    buffer[lastNameLen] = ',';
    buffer[lastNameLen + 1] = ' ';

    // Append firstName
    std::memcpy(buffer + lastNameLen + 2, firstName.c_str(), firstNameLen);

    // Null-terminate the string
    buffer[totalSize] = '\0';

    // Convert to std::string for the return value
    std::string result(buffer);

    // Clean up dynamically allocated memory
    delete[] buffer;

    return result;
}
~~~

## Header

~~~cpp
#pragma once
#include <string>
#include <algorithm>
#ifndef Program042
#define Program042
std::string concatName(std::string firstName, std::string lastName);
#endif Program042
~~~

## Existing test cases

~~~cpp
TEST(test42, concatName) {
	EXPECT_EQ("Doe, John", concatName("John", "Doe"));
	EXPECT_EQ("Last, First", concatName("First", "Last"));
	EXPECT_EQ("B, A", concatName("A", "B"));
	EXPECT_EQ(",, ,", concatName(",", ","));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Concatenate First and Last Name into One String](https://edabit.com/challenge/yN9Dkm5zTfyaDtrjx)
Published by [Helen Yu](https://edabit.com/user/mNMQvcxKSSvqqMYCH)

formatting language_fundamentals strings

Given two strings, `firstName` and `lastName`, return a single string in the format "last, first".

`concatName("First", "Last") ➞ "Last, First"`

`concatName("John", "Doe") ➞ "Doe, John"`

`concatName("Mary", "Jane") ➞ "Jane, Mary"`

Don't forget to `return` the result.

### Time Complexity:
The time complexity of this function is _O(n+m)_, where `n` is the length of lastName and `m` is the length of firstName. String concatenation involves creating a new string and copying the characters, so the total cost is proportional to the combined length of the inputs.

### Space Complexity:
The time complexity of this function is _O(n+m)_. A new string is created to store the result, which requires space equal to the combined length of the inputs `(n + m)`.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:Eby2RuU3)

Concatenating string manually using dynamic memory allocation:
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:qCO5pbpk)
Dynamic string manipulation is ~2.3x slower on average compared to string concatenation.
CPU time is approximately 4–5x higher than string concatenation.
While converting the `buffer` to a `std::string`, both the `buffer` and the `std::string` coexist briefly, making the peak memory usage **2 × O(n + m)**.
Dynamic string manipulation likely incurs overhead due to:
* Heap allocations: For managing dynamically growing buffers.
* Function calls: Added complexity in handling dynamic operations.
* Temporary object creation: May involve intermediate copies or buffers.

</details>
