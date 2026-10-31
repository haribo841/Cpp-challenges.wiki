# 046 String Odd or Even

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/046%20String%20Odd%20or%20Even.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/046%20String%20Odd%20or%20Even.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test46.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Given a string, return true if its length is even or false if the length is odd.
#include "046 String Odd or Even.h"
bool oddOrEven(std::string s) {
    int count = 0; // Counter for the string
    // Manually count characters in the string
    for (char c : s) {
        count++;
    }
    return count % 2 == 0;
}
~~~

## Header

~~~cpp
#pragma once
#include <string>
#ifndef Program046
#define Program046
bool oddOrEven(std::string s);
#endif Program046
~~~

## Existing test cases

~~~cpp
TEST(test46, oddOrEven) {
	EXPECT_EQ(true, oddOrEven("apples"));
	EXPECT_EQ(true, oddOrEven("banana"));
	EXPECT_EQ(true, oddOrEven("cherry"));
	EXPECT_EQ(false, oddOrEven("mango"));;
	EXPECT_EQ(false, oddOrEven("peach"));
	EXPECT_EQ(false, oddOrEven("pears"));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Is the String Odd or Even?](https://edabit.com/challenge/fD8ngvn5ny8SEdXin)
Published by [Mubashir Hassan](https://edabit.com/user/T6iBEE2jp7f7iEF2P)

conditions strings validation

Given a string, return `true` if its length is even or `false` if the length is odd.

```
oddOrEven("apples") ➞ true
// The word "apples" has 6 characters.
// 6 is an even number, so the program outputs true.
```

```
oddOrEven("pears") ➞ false
// "pears" has 5 letters, and 5 is odd.
// Therefore the program outputs false.
```

`oddOrEven("cherry") ➞ true`

### Time Complexity:
1. **String Length Calculation:**
* The `size()` method of a `std::string` is typically _O(1)_ because the length of the string is stored as a member variable in most implementations of `std::string`. Accessing this length does not require iterating over the string.
2. **Modulo Operation:**
* Calculating `𝑠.𝑠𝑖𝑧𝑒()%2` is an arithmetic operation and takes _O(1)_.
3. **Return Statement:**
* The function returns the result of a boolean expression, which is also _O(1)_.

In **Manual Counting** approach:
* The `for` loop iterates through each character in the string. If the length of the string is 𝑛, this operation takes _O(n)_.

### Space Complexity:
The time complexity of this function is _O(1)_.
1. **Auxiliary Space:**
* The function does not allocate any additional memory. It operates on the input string and returns a boolean value.
2. **Input String:**
* The function does not make any copies of the string or require extra storage.

![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:1jrUAZXF)
Manual approach:
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:BMEJjAPq)

</details>
