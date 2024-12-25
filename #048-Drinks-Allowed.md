# [Drinks Allowed?](https://edabit.com/challenge/Cf8Ta3KiTe2MkSMom)
Published by [Mubashir Hassan](https://edabit.com/user/T6iBEE2jp7f7iEF2P)

conditions language_fundamentals logic validation

A bartender is writing a simple program to determine whether he should serve drinks to someone. He only serves drinks to people **18 and older** and when **he's not on break**.

Given the person's age, and whether break time is in session, create a function which returns whether he should serve drinks.

`shouldServeDrinks(17, true) ➞ false`

`shouldServeDrinks(19, false) ➞ true`

`shouldServeDrinks(30, true) ➞ false`

Return `true` or `false`.

Some countries have a slightly higher drinking age, but for the purposes of this challenge, it will be **18**.

### Time Complexity:
The time complexity of this function is _O(1)_. Each operation (comparison and negation) is _O(1)_.

### Space Complexity:
The time complexity of this function is _O(1)_. The function uses no additional memory apart from the input values and the return value.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:K39NsYwS)