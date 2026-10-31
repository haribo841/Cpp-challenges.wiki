# 060 Slice of Pie

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/060%20Slice%20of%20Pie.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/060%20Slice%20of%20Pie.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test60.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a function that determines whether or not it's possible to split a pie fairly given these three parameters:
//1.Total number of slices.
//2.Number of recipients.
//3.How many slices each person gets.
#include "060 Slice of Pie.h"
bool equalSlices(int total, int people, int each) {
	return people * each <= total;
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program060
#define Program060
bool equalSlices(int total, int people, int each);
#endif Program060
~~~

## Existing test cases

~~~cpp
TEST(test60, equalSlices) {
	EXPECT_EQ(true, equalSlices(8, 3, 2));
	EXPECT_EQ(false, equalSlices(8, 3, 3));
	EXPECT_EQ(true, equalSlices(24, 12, 2));
	EXPECT_EQ(false, equalSlices(5, 6, 1));
	EXPECT_EQ(true, equalSlices(5, 0, 100));
	EXPECT_EQ(true, equalSlices(15, 2, 7));
	EXPECT_EQ(false, equalSlices(15, 2, 8));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Slice of Pie](https://edabit.com/challenge/zzv5CPD26cfv4pEQX)
Published by [Helen Yu](https://edabit.com/user/mNMQvcxKSSvqqMYCH)

algebra math validation

Create a function that determines whether or not it's possible to split a pie fairly given these three parameters:

1. Total number of slices.
2. Number of recipients.
3. How many slices each person gets.

The function will be in this form:

`equalSlices(total slices, no. recipients, slices each)`

```
equalSlices(11, 5, 2) ➞ true
// 5 people x 2 slices each = 10 slices < 11 slices
```

```
equalSlices(11, 5, 3) ➞ false
// 5 people x 3 slices each = 15 slices > 11 slices
```

`equalSlices(8, 3, 2) ➞ true`

`equalSlices(8, 3, 3) ➞ false`

`equalSlices(24, 12, 2) ➞ true`

Return (trivially) `true` if there are zero people.

It's fine not to use the entire pie.

All test parameters are integers.

Don't forget to `return` the result.

### Time Complexity:
The time complexity is _O(1)_. Multiplication and comparison operations are _O(1)_. The function does not contain loops or recursive calls.

### Space Complexity:
The space complexity is _O(1)_. The function uses a fixed amount of memory for parameters and does not allocate additional memory.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:pm6xuHrh)

</details>
