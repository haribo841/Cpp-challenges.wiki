# [Is the Word Singular or Plural?](https://edabit.com/challenge/9MjoHiQjGNSZ5Rwmd)
Published by [Helen Yu](https://edabit.com/user/mNMQvcxKSSvqqMYCH)

conditions strings validation

Create a function that takes in a word and determines whether or not it is plural. A plural word is one that ends in "s".

`isPlural("changes") ➞ true`

`isPlural("change") ➞ false`

`isPlural("dudes") ➞ true`

`isPlural("magic") ➞ false`

Don't forget to `return` the result.

Remember that return `true` _(boolean)_ is not the same as return `"true"` _(string)_.

This is an oversimplification of the English language. We are ignoring edge cases like "goose" and "geese", "fungus" and "fungi", etc.

### Time Complexity:
The time complexity is _O(1)_. Accessing the last character of a string using index or `word.back()` is a constant-time operation. Checking if the word is empty is also a constant-time operation.

### Space Complexity:
The space complexity is _O(1)_. The function uses a fixed amount of memory for the boolean result. No additional memory is allocated.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:Dm9IivDG)