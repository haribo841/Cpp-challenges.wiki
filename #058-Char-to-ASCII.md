# 058 Char to ASCII

[Implementation](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/058%20Char%20to%20ASCII.cpp) | [Header](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/ConsoleApplication1/058%20Char%20to%20ASCII.h) | [GoogleTest source](https://github.com/haribo841/Cpp-challenges/blob/14fb34d503c2e273a21234defe92874881d0342a/Tests/test.cpp) | [Catalog](Home)

## Build and run

Use ConsoleApplication1.sln and the repository's Visual Studio/NuGet workflow. Build the Tests project.

Set the test project's debugging command-line arguments to this GoogleTest filter:

~~~text
--gtest_filter=test58.*
~~~

The exact output executable location depends on the selected configuration.

This page reproduces the published source as inspected on 2026-10-31. It does not claim that a fresh C++ build, test run or benchmark was performed during the wiki update.

## Current implementation

~~~cpp
//Create a function that returns the ASCII value of the passed in character.
#include "058 Char to ASCII.h"
unsigned short ctoa(char c) {
	return c - '\0';
}
~~~

## Header

~~~cpp
#pragma once
#ifndef Program058
#define Program058
unsigned short ctoa(char c);
#endif Program058
~~~

## Existing test cases

~~~cpp
TEST(test58, ctoa) {
	EXPECT_EQ(32, ctoa(' '));
	EXPECT_EQ(65, ctoa('A'));
	EXPECT_EQ(66, ctoa('B'));
	EXPECT_EQ(67, ctoa('C'));
	EXPECT_EQ(68, ctoa('D'));
	EXPECT_EQ(69, ctoa('E'));
	EXPECT_EQ(70, ctoa('F'));
	EXPECT_EQ(71, ctoa('G'));
	EXPECT_EQ(72, ctoa('H'));
	EXPECT_EQ(73, ctoa('I'));
	EXPECT_EQ(74, ctoa('J'));
	EXPECT_EQ(75, ctoa('K'));
	EXPECT_EQ(76, ctoa('L'));
	EXPECT_EQ(77, ctoa('M'));
	EXPECT_EQ(78, ctoa('N'));
	EXPECT_EQ(79, ctoa('O'));
	EXPECT_EQ(80, ctoa('P'));
	EXPECT_EQ(81, ctoa('Q'));
	EXPECT_EQ(82, ctoa('R'));
	EXPECT_EQ(83, ctoa('S'));
	EXPECT_EQ(84, ctoa('T'));
	EXPECT_EQ(85, ctoa('U'));
	EXPECT_EQ(86, ctoa('V'));
	EXPECT_EQ(87, ctoa('W'));
	EXPECT_EQ(88, ctoa('X'));
	EXPECT_EQ(89, ctoa('Y'));
	EXPECT_EQ(90, ctoa('Z'));
	EXPECT_EQ(91, ctoa('['));
	EXPECT_EQ(92, ctoa('\\'));
	EXPECT_EQ(93, ctoa(']'));
	EXPECT_EQ(94, ctoa('^'));
	EXPECT_EQ(95, ctoa('_'));
	EXPECT_EQ(96, ctoa('`'));
	EXPECT_EQ(97, ctoa('a'));
	EXPECT_EQ(98, ctoa('b'));
	EXPECT_EQ(99, ctoa('c'));
	EXPECT_EQ(100, ctoa('d'));
	EXPECT_EQ(101, ctoa('e'));
	EXPECT_EQ(102, ctoa('f'));
	EXPECT_EQ(103, ctoa('g'));
	EXPECT_EQ(104, ctoa('h'));
	EXPECT_EQ(105, ctoa('i'));
	EXPECT_EQ(106, ctoa('j'));
	EXPECT_EQ(107, ctoa('k'));
	EXPECT_EQ(108, ctoa('l'));
	EXPECT_EQ(109, ctoa('m'));
	EXPECT_EQ(110, ctoa('n'));
	EXPECT_EQ(111, ctoa('o'));
	EXPECT_EQ(112, ctoa('p'));
	EXPECT_EQ(113, ctoa('q'));
	EXPECT_EQ(114, ctoa('r'));
	EXPECT_EQ(115, ctoa('s'));
	EXPECT_EQ(116, ctoa('t'));
	EXPECT_EQ(117, ctoa('u'));
	EXPECT_EQ(118, ctoa('v'));
	EXPECT_EQ(119, ctoa('w'));
	EXPECT_EQ(120, ctoa('x'));
	EXPECT_EQ(121, ctoa('y'));
	EXPECT_EQ(122, ctoa('z'));
	EXPECT_TRUE(true);
}
~~~

## Original notes

<details>
<summary>Preserved historical explanation or work-in-progress marker</summary>

Older notes may use a different implementation, external diagram or historical benchmark. They have not been re-benchmarked; the pinned source and tests above are authoritative.

# [Char-to-ASCII](https://edabit.com/challenge/TdcPGgdJda6XGJian)
Published by [Elgin](https://edabit.com/user/2dadqC2ko29Q59t7t)

algorithms numbers strings

Create a function that returns the ASCII value of the passed in character.

`ctoa('A') ➞ 65`

`ctoa('m') ➞ 109`

`ctoa('[') ➞ 91`

`ctoa('\') ➞ 92`

Don't forget to `return` the result.

### Time Complexity:
The time complexity is _O(1)_. Only a single operation (either subtraction or typecasting) is performed. These operations are constant-time.

### Space Complexity:
The space complexity is _O(1)_. Either subtraction or typecasting use a fixed amount of memory for input (`char c`) and output (`unsigned short`). No additional memory is allocated.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:2PdLhfOc)

</details>
