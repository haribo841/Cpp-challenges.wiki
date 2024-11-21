# [Concatenate First and Last Name into One String](https://edabit.com/challenge/yN9Dkm5zTfyaDtrjx)
Published by [Helen Yu](https://edabit.com/user/mNMQvcxKSSvqqMYCH)

formatting language_fundamentals strings

Given two strings, `firstName` and `lastName`, return a single string in the format "last, first".

`concatName("First", "Last") ➞ "Last, First"`

`concatName("John", "Doe") ➞ "Doe, John"`

`concatName("Mary", "Jane") ➞ "Jane, Mary"`

Don't forget to `return` the result.

### Time Complexity:
The time complexity of this function is _O(n+m)_, where `n` is the length of lastName and `m` is the length of firstName. String concatenation involves creating a new string and copying the characters, so the total cost is proportional to the combined length of the inputs.

### Space Complexity:
The time complexity of this function is _O(n+m)_. A new string is created to store the result, which requires space equal to the combined length of the inputs `(n + m)`.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:Eby2RuU3)

Concatenating string manually using dynamic memory allocation:
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:qCO5pbpk)
Dynamic string manipulation is ~2.3x slower on average compared to string concatenation.
CPU time is approximately 4–5x higher than string concatenation.
While converting the `buffer` to a `std::string`, both the `buffer` and the `std::string` coexist briefly, making the peak memory usage **2 × O(n + m)**.
Dynamic string manipulation likely incurs overhead due to:
* Heap allocations: For managing dynamically growing buffers.
* Function calls: Added complexity in handling dynamic operations.
* Temporary object creation: May involve intermediate copies or buffers.