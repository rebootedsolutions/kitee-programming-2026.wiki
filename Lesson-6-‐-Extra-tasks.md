## Exercise 7 — Shopping List Basics (add, remove, count)

You have an array called `shoppingList` (strings).

### Task

1. Start with these items: `["Milk", "Bread", "Eggs"]`
2. Add `"Coffee"` to the **end**
3. Add `"Apples"` to the **beginning**
4. Remove the **last** item and store it in a variable called `removedItem`
5. Print the final list and some info

### Output requirements (console)

Print exactly these 4 lines:

* `Shopping list: <array>`
* `Items count: <number>`
* `Removed item: <string>`
* `First item: <string>`

### Operator / method hints

* `[]`
* `.push()`
* `.unshift()`
* `.pop()`
* `.length`
* `[0]`
* `console.log()`

---

## Exercise 8 — Fix a Wrong Value (index access + replace)

You have an array called `scores` (numbers):
`[10, 20, 999, 40, 50]`

### Task

1. The value `999` is wrong. Replace it with `30`.
2. Print the array before and after the fix.
3. Also print the last value using the “length - 1” idea.

### Output requirements (console)

Print exactly these 3 lines:

* `Before: <array>`
* `After: <array>`
* `Last score: <number>`

### Operator / method hints

* `[index]`
* `=`
* `.length`
* `scores[scores.length - 1]`

---

## Exercise 9 — Remove an Item by Name (find + splice)

You have an array called `students` (strings):
`["Amina", "Omar", "Li", "Sara", "Noah"]`

### Task

1. Check if `"Li"` exists in the array.
2. If it exists, remove `"Li"` from the array (remove by **index**, not by hardcoding position).
3. If it does not exist, do nothing.
4. Print the result.

### Output requirements (console)

Print exactly these 3 lines:

* `Before: <array>`
* `Li exists: <true or false>`
* `After: <array>`

### Operator / method hints

* `.includes()` **or** `.indexOf()`
* `!==`
* `.splice(startIndex, deleteCount)`
* `if ()`
* `()`

---

## Exercise 10 — CSV Text ↔ Array (split + join)

You have a string:
`"red,blue,green,yellow"`

### Task

1. Convert the string into an array of colors.
2. Print the array.
3. Convert the array back into a string, but this time separated by `" | "` (space, pipe, space).
4. Print the new string.

### Output requirements (console)

Print exactly these 3 lines:

* `Original text: <string>`
* `Colors array: <array>`
* `Joined text: <string>`

### Operator / method hints

* `.split(",")`
* `.join(" | ")`
* `console.log()`

---

## Exercise 11 — Top 3 High Scores (sort + slice + loop) **(Hardest)**

You have an array called `highScores`:
`[55, 120, 87, 120, 30, 99]`

### Task

1. Sort the scores from **highest to lowest**.
2. Take the **top 3** scores into a new array called `top3`.
3. Print:

   * the sorted array
   * the top 3 array
4. Then print a ranking list like:

   * `1) <score>`
   * `2) <score>`
   * `3) <score>`

### Output requirements (console)

Print exactly:

* `Sorted scores: <array>`
* `Top 3: <array>`
* `1) <number>`
* `2) <number>`
* `3) <number>`

### Operator / method hints

* `.sort((a, b) => b - a)` (number sorting)
* `.slice(start, end)`
* `for (...)` **or** `for...of`
* `.length`
* `console.log()`

