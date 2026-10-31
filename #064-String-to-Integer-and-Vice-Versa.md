# 064 String to Integer and Vice Versa

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/064%20String%20to%20Integer%20and%20Vice%20Versa.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/064%20String%20to%20Integer%20and%20Vice%20Versa.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test64.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Write two functions :
//toInt() : A function to convert a string to an integer.
//toStr() : A function to convert an integer to a string.
#include "064 String to Integer and Vice Versa.h"
int toInt(std::string string) {
    int i = 0;
    // Traversing string
    for (char c : string) {
        // Checking if the element is number
        if (c >= '0' && c <= '9') {
            i = i * 10 + (c - '0');
        }
    }
    return i;
}

std::string toStr(int integer) {
    std::string result;
    bool isNegative = integer < 0;
    if (isNegative) {
        integer = -integer;
    }
    do {
        result += '0' + (integer % 10); // Extract the last digit
        integer /= 10;
    } while (integer > 0);

    if (isNegative) {
        result += '-';
    }
    std::reverse(result.begin(), result.end());
    return result;
}
~~~

## Header

~~~cpp
#pragma once
#include <string>
#ifndef Program064
#define Program064
int toInt(std::string string);
std::string toStr(int integer);
#endif Program064
~~~

## Existing test cases

~~~cpp
TEST(test64, toInt) {
	EXPECT_EQ(37, toInt("37"));
	EXPECT_EQ(113, toInt("113"));
	EXPECT_EQ(5, toInt("5"));
	EXPECT_EQ(5231, toInt("5231"));
	EXPECT_TRUE(true);
}

TEST(test64, toStr) {
	EXPECT_EQ("37", toStr(37));
	EXPECT_EQ("113", toStr(113));
	EXPECT_EQ("5", toStr(5));
	EXPECT_EQ("5231", toStr(5231));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [String to Integer and Vice Versa](https://edabit.com/challenge/R9N4ek3h7qdyd7vj8)
Published by [Helen Yu](https://edabit.com/user/mNMQvcxKSSvqqMYCH)

language_fundamentals strings

Write two functions:
1. `toInt()` : A function to convert a string to an integer.
2. `toStr()` : A function to convert an integer to a string.

`toInt("77") ➞ 77`

`toInt("532") ➞ 532`

`toStr(77) ➞ "77"`

`toStr(532) ➞ "532"`

Don't forget to `return` the result.

---
This table summarizes six approaches to converting a string to an integer, ranked by speed based on benchmark data.

| **Rank** | **Approach**        | **Time Complexity** | **Space Complexity** | **Memory Usage**          | **Notes**                                                                 |
|----------|---------------------|----------------------|-----------------------|---------------------------|---------------------------------------------------------------------------|
| **1**    | **Manual Loop**     | O(n)            | O(1)             | Minimal (direct parsing)  | Fastest due to low overhead. Requires careful implementation for edge cases. |
| **2**    | **`atoi`**          | O(n)            | O(1)             | Minimal (direct parsing)  | Fast, but unsafe as it lacks error handling for invalid inputs.             |
| **3**    | **`strtol`**        | O(n)            | O(1)             | Minimal (uses pointers)   | Similar speed to `atoi`, but safer with error handling (`errno`).           |
| **4**    | **`std::stoi`**     | O(n)            | O(1)             | Moderate (std library)    | Modern and safe. Slower than manual or C-style approaches due to overhead.  |
| **5**    | **`sscanf_s`**      | O(n)            | O(1)             | Moderate (runtime checks) | Safer than `sscanf`, but slower than `atoi` and `strtol`.                   |
| **6**    | **`std::stringstream`** | O(n)         | O(n)             | High (stream management)  | Slowest due to stream creation and management. Most flexible, type-safe.    |

---

### Time Complexity:

**1. Number of Digits in the Integer:**
* The time required to convert an integer to a string is proportional to the number of digits in the integer because each digit must be processed and converted into a character.
* The number of digits in an integer `x` is proportional to log₁₀(|x|) + 1, where |x| is the absolute value of the integer.

Hence, the time complexity is: _O(log₁₀(|x|))_

This is equivalent to _O(log₁₀(n))_, where 𝑛 is the magnitude of the input integer.

**2. Additional Overheads:**
* Library functions like `std::to_string` internally handle formatting, so there might be constant-time overheads for function calls and memory management. However, these are negligible compared to the digit-processing loop.

### Space Complexity:
**1. String Storage:**
* The resulting string requires space proportional to the number of digits in the integer plus 1 for the null-terminator (if applicable).
*  The space complexity is: _O(log₁₀(n))_

**2. Temporary Storage:**
* Depending on implementation, some temporary buffers might be used, but they typically have space complexity _O(log₁₀(n))_, dominated by the string storage itself.

---

Manual Loop:
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:ZfOQbNP2)
Refined Manual Loop:
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:jO0TQW9N)
stoi:
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:TG8Qr5d6)
atoi:
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:GaH38N53)
stringstream:
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:KZVvUeq7)
sscanf:
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:NDDZEDAw)
sscanf_s:
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:xABzl5Nl)
strtol:
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:wpFWt1CR)

---

Manual Loop:
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:82aRA0ir)
to_string:
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:mwI9lYsV)

</details>
