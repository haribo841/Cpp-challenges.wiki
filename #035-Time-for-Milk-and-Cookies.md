# [Is it Time for Milk and Cookies?](https://edabit.com/challenge/2XSQ56rSm47oH8fyF)
Published by [Alex Golubov](https://edabit.com/user/2fczN3Aos7Gunvg4k)

dates validation

Christmas Eve is almost upon us, so naturally we need to prepare some milk and cookies for Santa! Create a function that accepts a `(year, month, day)` of date and returns `true` if it's Christmas Eve (December 24th) and `false` otherwise. Keep in mind that `month` of Date is 0 based, meaning December is the 11th month while January is 0.

`timeForMilkAndCookies(2013, 11, 24) ➞ true`

`timeForMilkAndCookies(2013, 0, 23) ➞ false`

`timeForMilkAndCookies(3000, 11, 24) ➞ true`

Dates in C++ are zero based.

### Time Complexity:
The time complexity of `timeForMilkAndCookies` is _O(1)_, or constant time, because it only involves two comparisons (one for the month and one for the day), which do not depend on the values of `year`, `month`, or `day`.

### Space Complexity:
The space complexity is also _O(1)_, as the function only uses a fixed amount of memory to store the input parameters (`year`, `month`, `day`) and the boolean result.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:cumLbwXW)