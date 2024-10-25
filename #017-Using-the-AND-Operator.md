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