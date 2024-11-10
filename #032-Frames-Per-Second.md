# [Frames Per Second](https://edabit.com/challenge/jX2Hjsk5Xf6T3qdur)
Published by [NoisNette](https://edabit.com/user/3vfSPbjTxjLDjeDzz)

algorithms language_fundamentals math numbers

Create a function that returns the number of frames shown in a given number of minutes for a certain FPS.

`frames(1, 1) ➞ 60`

`frames(10, 1) ➞ 600`

`frames(10, 25) ➞ 15000`

FPS stands for "frames per second" and it's the number of frames a computer screen shows every second.

### Time Complexity:
The time complexity of `frames` is _O(1)_, or constant time, as it involves a fixed number of multiplications, which do not depend on the values of `minutes` or `fps`.

### Space Complexity:
The space complexity is also _O(1)_, since the function only requires memory for the input integers `minutes`, `fps`, and the result, all of which use a constant amount of space.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:9ejwtwdk)