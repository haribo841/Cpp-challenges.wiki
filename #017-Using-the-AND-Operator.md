# 017 Using the And Operator

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/017%20Using%20the%20And%20Operator.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/017%20Using%20the%20And%20Operator.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test17.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Consider a && b:
//a is checked if it is true or false.
//If a is false, false is returned.
//b is checked if it is true or false.
//If b is false, false is returned.
//Otherwise, true is returned (as both a and b are therefore true ).
//Rembember that the default value for bool is false. (eg. var c = new bool(); c is false.)
//The && operator will only return true for true && true.
//Make a function using the && operator.
#include "016 Basic Variable Assignment.h"
bool andAnd(bool a, bool b) {
	return a && b;
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program017
#define Program017
bool andAnd(bool a, bool b);
#endif Program017
~~~

## Existing test cases

~~~cpp
TEST(test17, andAnd) {
	EXPECT_EQ(true, andAnd(true, true));
	EXPECT_EQ(false, andAnd(true, false));
	EXPECT_EQ(false, andAnd(false, true));
	EXPECT_EQ(false, andAnd(false, false));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Using the && Operator](https://edabit.com/challenge/idpsTQRxMfEPfMu2x)
Published by [CppPythonDude](https://edabit.com/user/jP583n9XgXk2phWwr)

language_fundamentals logic validation

C++ has a logical operator `&&`, which can also be written as "and" (for users without & on their keyboard). The `&&` operator is very useful, it takes in two values. For example, `a&&b` works like:

* `a` is checked if it is `true` or `false`.
* Same with `b` if `a` is `true`. If `a` is `false`, return `false`
* Return `true` if `a` and `b` are `true` and `false` otherwise.

The `&&` operator is equivalent to this function (it doesn't use any shortcuts so it is easier to understand for beginners):
```
bool AND(bool a, bool b){
  if (a == false) {
    return false; // stops function and returns false
  }
  else if (b == true){ // "a" must be true because it would return otherwise
    return true;
  } else {
    return false;
  }
}
```
So, `&&` will only return `true` for `true&&true`.

Make a function using `&&`.

`andAnd(true, false) ➞ false`

`andAnd(true, true) ➞ true`

`andAnd(false, true) ➞ false`

`andAnd(false, false) ➞ false`

![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:SHJqM0lr)

### Time Complexity:
The time complexity of andAnd is _O(1)_, or constant time. This is because evaluating `a && b` involves a single logical operation, which does not depend on the input size.

The short-circuit behavior of && (if a is false, b is not evaluated) does not change the time complexity, as each logical operation is still performed in constant time.

### Space Complexity:
The space complexity is also _O(1)_, as we only store two boolean values and return a single boolean result, both of which require a constant amount of memory.

![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:t4ZVNa6l)

</details>
