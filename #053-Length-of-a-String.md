# 053 Length of a String

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/053%20Length%20of%20a%20String.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/053%20Length%20of%20a%20String.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test53.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Write a function that returns the length of a string.
//Make your function recursive.
#include "053 Length of a String.h"
int length(std::string str) {
    if (str == "\0")
        return 0;
    else
        return 1 + length(str.c_str() + 1);
}
~~~

## Header

~~~cpp
#pragma once
#include <string>
#ifndef Program053
#define Program053
int length(std::string str);
#endif Program053
~~~

## Existing test cases

~~~cpp
TEST(test53, length) {
	EXPECT_EQ(8, length("shipment"));
	EXPECT_EQ(5, length("apple"));
	EXPECT_EQ(4, length("make"));
	EXPECT_EQ(1, length("a"));
	EXPECT_EQ(0, length(""));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Recursion: Length of a String](https://edabit.com/challenge/LLghsZNEvYKMXvjzf)
Published by [Matt](https://edabit.com/user/BkPgkDQGHm66X4Qai)

language_fundamentals recursion strings

Write a function that returns the length of a string. **Make your function recursive.**

`length("apple") ➞ 5`

`length("make") ➞ 4`

`length("a") ➞ 1`

`length("") ➞ 0`

### Time Complexity:
Approach 1: _O(n²)_
* `str.empty()`: This operation checks whether the string is empty, and it has a constant time complexity, _O(1)_.
* `str.substr(1)`: This operation creates a new string by copying all characters of the input string except the first one. The cost of this operation is proportional to the length of the substring being created. For a string of length 𝑛, this takes _O(n)_.
* The function is called recursively 𝑛 times (once for each character in the string until it becomes empty).
* Each recursive call involves _O(n)_ work for creating the substring.
* Thus, the overall time complexity is the sum of the costs of all recursive calls:
_O(n)_+_O(n-1)_+_O(n-2)_+...+_O(1)_=_O(n²)_

If we could use `const char*` instead of `std::string`: _O(n)_
* Each recursive call processes one character of the string.
* If the string has 𝑛 characters, there are 𝑛 recursive calls (one for each character, plus a final call for the null terminator).

### Space Complexity:
Approach 1: _O(n²)_
* In each recursive call, a new substring is created using `str.substr(1)`.
* For a string of length 𝑛:
  * The first call creates a substring of length 𝑛-1.
  * The second call creates a substring of length 𝑛-2, and so on.
* Each substring requires memory proportional to its length.
* The total memory used for all substrings is:
_O(n)_+_O(n-1)_+_O(n-2)_+...+_O(1)_=_O(n²)_

If we could use `const char*` instead of `std::string`: _O(n)_
* The function uses a recursive approach, which means each call adds a frame to the call stack.
* For a string of length 𝑛, there are 𝑛+1 recursive calls (one for each character and one for the base case).
* The stack frames occupy _O(n)_ space, as there are 𝑛 active frames at the deepest point of recursion.

Approach 1:
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:KCMWbWhT)
Approach 2:
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:I8d9NJAa)

</details>
