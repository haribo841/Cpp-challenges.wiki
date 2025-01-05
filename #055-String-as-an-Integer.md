# [Return a String as an Integer](https://edabit.com/challenge/vxyyw6gjgaaoRzXEA)
Published by [christos Merinopoulos](https://edabit.com/user/CBwziWoAPy7qfE5MM)

language_fundamentals numbers strings

Create a function that takes a string and returns it as an integer.

`StringInt("6") ➞ 6`

`StringInt("1000") ➞ 1000`

`StringInt("12") ➞ 12`

All numbers will be whole.

All numbers will be positive.

### Time Complexity:
Approach 1:

**1. Outer Loop:**
* The outer loop runs 𝑛 times, where 𝑛 is the length of the string.

**2. Inner Loop:**
* For each iteration of the outer loop (at position 𝑖), the inner loop calculates 10<sup>length−𝑖−1</sup> by multiplying in 
length−𝑖−1 steps.
* The inner loop runs 𝑛−1+𝑛−2+⋯+1 times in total across all iterations of the outer loop.
* Total inner loop iterations $= \frac{(n-1)*n}{2}=O(n^2)$

**3. Other Operations:**
* Subtracting `'0'` and performing multiplications/additions in the outer loop are _O(1)_ operations.

Approach 2:

* The function processes each character of the string exactly once in a loop.
* If the input string has 𝑛 characters, the function performs _O(n)_ operations.

### Space Complexity:
Approach 1:

* The function uses:
  * A single integer variable `result` for storing the result.
  * Temporary variables like `length`, `counter`, `power`, and the loop indices.
* The function uses a single integer variable `result` to store the computed integer.
* No additional memory is allocated based on the size of the input.

Approach 2:

* All these variables take _O(1)_ space.
* No additional memory is allocated based on the size of the input.

Approach 1:
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:NX1oVM0f)
Approach 2:
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:9bpQ4ntP)