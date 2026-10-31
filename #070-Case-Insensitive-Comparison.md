# 070 Case Insensitive Comparison

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/070%20Case%20Insensitive%20Comparison.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/070%20Case%20Insensitive%20Comparison.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test70.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Write a function that validates whether two strings are identical. Make it case insensitive.
#include "070 Case Insensitive Comparison.h"
#include <algorithm>

bool match(std::string str1, std::string str2) {
    return std::equal(str1.begin(), str1.end(),
        str2.begin(), str2.end(),
        [](char c1, char c2) {
            return std::tolower(c1) == std::tolower(c2);
        });
}
~~~

## Header

~~~cpp
#pragma once
#include <string>
#ifndef Program070
#define Program070
bool match(std::string str1, std::string str2);
#endif Program070
~~~

## Existing test cases

~~~cpp
TEST(test70, match) {
	EXPECT_EQ(true, match("hello", "hELLo"));
	EXPECT_EQ(true, match("hey", "hey"));
	EXPECT_EQ(true, match("venom", "VENOM"));
	EXPECT_EQ(true, match("maGIciAN", "magician"));
	EXPECT_EQ(true, match("stupIFy", "stupifY"));
	EXPECT_EQ(false, match("bald", "blad"));
	EXPECT_EQ(false, match("motive", "emotive"));
	EXPECT_EQ(false, match("mask", "mAskinG"));
	EXPECT_EQ(false, match("skim", "skimp"));
	EXPECT_EQ(false, match("EXCEl", "exceLs"));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Case Insensitive Comparison](https://edabit.com/challenge/ZbhnvGYsHRuXA4kkY)
Published by [Matt](https://edabit.com/user/BkPgkDQGHm66X4Qai)

language_fundamentals strings validation

Write a function that validates whether two strings are identical. Make it case insensitive.

`match("hello", "hELLo") ➞ true`

`match("motive", "emotive") ➞ false`

`match("venom", "VENOM") ➞ true`

`match("mask", "mAskinG") ➞ false`

---

### Time Complexity:

Approach 1

**1. Conversion to Lowercase:**
* The `std::transform` function iterates through each character of the string, taking _O(n₁)_ for `str1` and _O(n₂)_ or `str2`, where 𝑛₁ and 𝑛₂ are the lengths of `str1` and `str2` respectively.

**2. Comparison:**
* Comparing the two strings takes _O(min(n₁, n₂))_, as the comparison halts as soon as a mismatch is found.

Approach 2

* The `std::tolower` function operates in _O(1)_ for each character.
* The `std::equal`  function compares up to the smaller length of the two strings, so the worst-case time complexity is _O(min(n₁, n₂))_, where 𝑛₁ and 𝑛₂ are the lengths of `str1` and `str2`.

### Space Complexity:

* The `std::transform` function modifies the strings in place, so no extra space is allocated.
* Constant space is used apart from input strings.
* No additional storage is required; characters are compared directly during traversal.

---

Approach 1
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:SS9O2dEo)

Approach 2
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:cZESHumd)

</details>
