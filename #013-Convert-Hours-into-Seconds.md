# [Convert Hours into Seconds](https://edabit.com/challenge/y9Jhs33vdts5GPMW7)
Published by [Matt](https://edabit.com/user/BkPgkDQGHm66X4Qai)

language_fundamentals math numbers

Write a function that converts hours into seconds.

`howManySeconds(2) ➞ 7200`

`howManySeconds(10) ➞ 36000`

`howManySeconds(24) ➞ 86400`

60 seconds in a minute, 60 minutes in an hour

Don't forget to return the result.

### Time Complexity:
The time complexity of the howManySeconds function is  _O(1)_.
Converting hours into seconds simply involves multiplying the number of hours by 3600 (the number of seconds in an hour). Multiplication is a constant-time operation, so the time complexity does not depend on the size of the input.

### Space Complexity:
The space complexity is also _O(1)_. The function only needs to store the input hours and the result of the multiplication, both of which require a constant amount of space.

![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:hx1lrDhc)