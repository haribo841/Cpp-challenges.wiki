# 071 Difference of Max and Min Numbers in Array

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/071%20Difference%20of%20Max%20and%20Min%20Numbers%20in%20Array.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/071%20Difference%20of%20Max%20and%20Min%20Numbers%20in%20Array.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test71.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a function that takes an array and returns the difference between the biggest and smallest numbers
#include "071 Difference of Max and Min Numbers in Array.h"
int differenceMaxMin(std::vector<int> arr) {
	int largest = arr[0];
	int smallest = largest;
	for (int element : arr) {
		if (element > largest) largest = element;
		else if (element < smallest) smallest = element;
	}
	return largest - smallest;
}
~~~

## Header

~~~cpp
#pragma once
#include <vector>
#include <algorithm>
#ifndef Program071
#define Program071
int differenceMaxMin(std::vector<int> arr);
#endif Program071
~~~

## Existing test cases

~~~cpp
TEST(test71, differenceMaxMin) {
	EXPECT_EQ(90, differenceMaxMin(std::vector<int>{ 10, 4, 1, 2, 8, 91 }));
	EXPECT_EQ(124, differenceMaxMin(std::vector<int>{ -70, 43, 34, 54, 22 }));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Difference of Max and Min Numbers in Array](https://edabit.com/challenge/vXx97vHQfhv2HjsAq)
Published by [Helen Yu](https://edabit.com/user/mNMQvcxKSSvqqMYCH)

arrays loops math numbers

Create a function that takes an array and returns the **difference** between the biggest and smallest numbers.

```
differenceMaxMin([10, 4, 1, 4, -10, -50, 32, 21]) ➞ 82
// Smallest number is -50, biggest is 32.
```

```
differenceMaxMin([44, 32, 86, 19]) ➞ 67
// Smallest number is 19, biggest is 86.
```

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
