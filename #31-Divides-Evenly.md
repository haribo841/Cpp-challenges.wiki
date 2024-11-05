# [Divides Evenly](https://edabit.com/challenge/EdWGFAXhHTjwE2uAg)
Published by [Matt](https://edabit.com/user/BkPgkDQGHm66X4Qai)

math numbers validation

Given two integers, `a` and `b`, return `true` if `a` can be divided evenly by `b`. Return `false` otherwise.

```
dividesEvenly(98, 7) ➞ true
// 98/7 = 14 
```

```
dividesEvenly(85, 4) ➞ false
// 85/4 = 21.25
```

`a` will always be greater than or equal to `b`.

### Time Complexity:
The time complexity of `dividesEvenly` is _O(1)_. The function performs a single modulus operation, which is a constant-time operation that does not depend on the values of `a` and `b`.

### Space Complexity:
The space complexity is also _O(1)_. The function requires space for the input integers `a` and `b` and the boolean result, all of which occupy a constant amount of memory.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:gmPJmHby)