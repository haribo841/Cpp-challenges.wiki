# [String to Integer and Vice Versa](https://edabit.com/challenge/R9N4ek3h7qdyd7vj8)
Published by [Helen Yu](https://edabit.com/user/mNMQvcxKSSvqqMYCH)

language_fundamentals strings

Write two functions:
1. `toInt()` : A function to convert a string to an integer.
2. `toStr()` : A function to convert an integer to a string.

`toInt("77") ➞ 77`

`toInt("532") ➞ 532`

`toStr(77) ➞ "77"`

`toStr(532) ➞ "532"`

Don't forget to `return` the result.

---
This table summarizes six approaches to converting a string to an integer, ranked by speed based on benchmark data.

| **Rank** | **Approach**        | **Time Complexity** | **Space Complexity** | **Memory Usage**          | **Notes**                                                                 |
|----------|---------------------|----------------------|-----------------------|---------------------------|---------------------------------------------------------------------------|
| **1**    | **Manual Loop**     | O(n)            | O(1)             | Minimal (direct parsing)  | Fastest due to low overhead. Requires careful implementation for edge cases. |
| **2**    | **`atoi`**          | O(n)            | O(1)             | Minimal (direct parsing)  | Fast, but unsafe as it lacks error handling for invalid inputs.             |
| **3**    | **`strtol`**        | O(n)            | O(1)             | Minimal (uses pointers)   | Similar speed to `atoi`, but safer with error handling (`errno`).           |
| **4**    | **`std::stoi`**     | O(n)            | O(1)             | Moderate (std library)    | Modern and safe. Slower than manual or C-style approaches due to overhead.  |
| **5**    | **`sscanf_s`**      | O(n)            | O(1)             | Moderate (runtime checks) | Safer than `sscanf`, but slower than `atoi` and `strtol`.                   |
| **6**    | **`std::stringstream`** | O(n)         | O(n)             | High (stream management)  | Slowest due to stream creation and management. Most flexible, type-safe.    |

---

### Time Complexity:

**1. Number of Digits in the Integer:**
* The time required to convert an integer to a string is proportional to the number of digits in the integer because each digit must be processed and converted into a character.
* The number of digits in an integer `x` is proportional to log₁₀(|x|) + 1, where |x| is the absolute value of the integer.

Hence, the time complexity is: _O(log₁₀(|x|))_

This is equivalent to _O(log₁₀(n))_, where 𝑛 is the magnitude of the input integer.

**2. Additional Overheads:**
* Library functions like `std::to_string` internally handle formatting, so there might be constant-time overheads for function calls and memory management. However, these are negligible compared to the digit-processing loop.

### Space Complexity:
**1. String Storage:**
* The resulting string requires space proportional to the number of digits in the integer plus 1 for the null-terminator (if applicable).
*  The space complexity is: _O(log₁₀(n))_

**2. Temporary Storage:**
* Depending on implementation, some temporary buffers might be used, but they typically have space complexity _O(log₁₀(n))_, dominated by the string storage itself.

---

Manual Loop:
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:ZfOQbNP2)
Refined Manual Loop:
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:jO0TQW9N)
stoi:
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:TG8Qr5d6)
atoi:
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:GaH38N53)
stringstream:
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:KZVvUeq7)
sscanf:
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:NDDZEDAw)
sscanf_s:
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:xABzl5Nl)
strtol:
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:wpFWt1CR)

---

Manual Loop:
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:82aRA0ir)
to_string:
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:mwI9lYsV)