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