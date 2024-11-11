# [Buggy Code (Part 5)](https://edabit.com/challenge/xrxtu8H8pGig8FLLX)
Published by [Mubashir Hassan](https://edabit.com/user/T6iBEE2jp7f7iEF2P)

bugs data_structures loops numbers

**Mubashir** created an infinite loop! Help him by fixing the code in the code tab to pass this challenge. Look at the examples below to get an idea of what the function should do.

`printArray(1) ➞ [1]`

`printArray(3) ➞ [1, 2, 3]`

`printArray(6) ➞ [1, 2, 3, 4, 5, 6]`

**READ EVERY WORD CAREFULLY, CHARACTER BY CHARACTER!**

Don't overthink this challenge; it's not supposed to be hard.

### Time Complexity:
The `for` loop iterates `n` times, pushing each integer from `1` to `n` into the `newArray` vector.
Each `push_back` operation on the vector is amortized **O(1)** time, so the total time for `n` insertions is **O(n)**.
Thus, the **time complexity is O(n)**.

### Space Complexity:
The function uses a vector `newArray` to store `n` integers, where each integer requires a constant amount of space.
Therefore, the **space complexity is also O(n)**, as it requires space proportional to the number of elements `n` in the output vector.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:Lx9tnIQh)