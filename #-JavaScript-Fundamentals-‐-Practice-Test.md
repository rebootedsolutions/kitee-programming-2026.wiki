# JavaScript Fundamentals - Practice Test

**Purpose:** Practice questions to prepare for the JavaScript Fundamentals Assessment (Lessons 1-10).

**Instructions:**
- Work through these questions at your own pace
- Focus on explaining WHY the code behaves the way it does
- You don't need to memorize syntax - we want to see that you understand the concepts
- Check your understanding with the provided answers

---

## Practice Question 1: Variables and Data Types

Look at this code:

```javascript
let score = "100";
let bonus = 25;
let finalScore = score + bonus;
let doubled = score * 2;
```

**Part A:** What is the value of `finalScore`? Explain why JavaScript gives this result.

**Part B:** What is the value of `doubled`? Explain why this behaves differently from Part A.

**Part C:** The developer clearly wanted `finalScore` to be 125. What mistake did they make when writing this code?

<details>
<summary>Answer</summary>

**A:** `finalScore` = "10025" (string). The `+` operator with a string performs concatenation - JavaScript converts 25 to "25" and joins the strings together.

**B:** `doubled` = 200 (number). The `*` operator only works with numbers, so JavaScript automatically converts "100" to the number 100 before multiplying.

**C:** The mistake is on line 1: `score` is defined as a string `"100"` (with quotes) when it should be a number `100` (without quotes). Fix the root cause by writing `let score = 100;`

</details>

---

## Practice Question 2: Comparison and Logic

Explain what each expression evaluates to and **why**:

```javascript
// Expression A
0 === false

// Expression B
0 == false

// Expression C
let username = "";
if (username) {
  console.log("Hello, " + username);
} else {
  console.log("No username");
}

// Expression D
let result = null || "default";
```

**For each one:** What is the result, and explain the reasoning.

<details>
<summary>Answer</summary>

**A:** `false` - The `===` operator checks both type AND value. `0` is a number, `false` is a boolean - different types, so the result is false.

**B:** `true` - The `==` operator converts types before comparing. `false` becomes `0`, then `0 == 0` is true.

**C:** Prints "No username" - An empty string `""` is a "falsy" value in JavaScript. When used in an `if` condition, it's treated as false.

**D:** `result` = "default" - The `||` operator returns the first "truthy" value. `null` is falsy, so it moves to the next value and returns "default".

</details>

---

## Practice Question 3: Conditional Logic

Look at this ticket pricing code:

```javascript
function getTicketPrice(age, isStudent) {
  if (age < 12) {
    return 5;
  }
  if (isStudent) {
    return 8;
  }
  if (age >= 65) {
    return 10;
  }
  return 15;
}
```

**Part A:** What price does a 70-year-old student get? Trace through the code step by step.

**Part B:** Is this the intended behavior? The rules say seniors (65+) should pay 10€. What's the problem with the code's logic?

**Part C:** How would you fix the order of conditions to handle this correctly?

<details>
<summary>Answer</summary>

**A:** A 70-year-old student gets 8€. Step by step:
1. `age < 12` → `70 < 12` → false, skip
2. `isStudent` → true, **return 8** (stops here, never checks age >= 65)

**B:** This is probably NOT intended. A 70-year-old student pays 8€, but a 70-year-old non-student pays 10€. The student discount (8€) is worse than the senior price (10€) for elderly students.

**C:** Check senior status before student status, OR combine the conditions to give seniors the better price:
```javascript
if (age >= 65) {
  return 10;  // Seniors always get senior price
}
if (isStudent) {
  return 8;
}
```
Or let seniors choose the better deal by checking which price is lower.

</details>

---

## Practice Question 4: Functions and Scope

What does this code print? Explain each line of output.

```javascript
let count = 1;

function addToCount(amount) {
  let count = 10;
  count = count + amount;
  console.log("Inside function:", count);
}

addToCount(5);
console.log("Outside function:", count);

function actuallyAddToCount(amount) {
  count = count + amount;
  console.log("After adding:", count);
}

actuallyAddToCount(5);
console.log("Final value:", count);
```

<details>
<summary>Answer</summary>

**Output:**
```
Inside function: 15
Outside function: 1
After adding: 6
Final value: 6
```

**Explanation:**

- `addToCount(5)`: Creates a LOCAL variable `count = 10` (shadows the global). Adds 5 to get 15. The global `count` is unchanged.

- First `console.log`: Global `count` is still 1 - the function's local variable didn't affect it.

- `actuallyAddToCount(5)`: No `let` inside, so it uses the GLOBAL `count`. Adds 5 to 1, making it 6.

- Final `console.log`: Global `count` is now 6 - this function DID modify it.

**Key concept:** `let` inside a function creates a new local variable. Without `let`, JavaScript uses the existing variable from outer scope.

</details>

---

## Practice Question 5: Array Methods

Look at this code and explain what it does:

```javascript
const orders = [
  { customer: "Matti", total: 45, delivered: true },
  { customer: "Anna", total: 120, delivered: false },
  { customer: "Pekka", total: 30, delivered: true },
  { customer: "Maria", total: 85, delivered: false }
];

const result1 = orders.filter(order => order.delivered);

const result2 = orders.map(order => order.customer);

const result3 = orders
  .filter(order => !order.delivered)
  .map(order => order.customer + " owes " + order.total + "€");
```

**Part A:** What is `result1`? Explain what `filter` does here.

**Part B:** What is `result2`? Explain what `map` does here.

**Part C:** What is `result3`? Explain step by step how the chained methods work together.

<details>
<summary>Answer</summary>

**A:** `result1` = the Matti and Pekka order objects (the two with `delivered: true`).

`filter` goes through each order and keeps only the ones where `order.delivered` is true. It returns a new array with just those items.

**B:** `result2` = ["Matti", "Anna", "Pekka", "Maria"]

`map` transforms each order object into just the customer name. It returns a new array with one transformed item for each original item.

**C:** `result3` = ["Anna owes 120€", "Pekka owes 85€"]

Step by step:
1. `filter(order => !order.delivered)` - keeps only orders where delivered is false (Anna and Maria)
2. `map(...)` - transforms each of those into a string like "Anna owes 120€"

Wait, Maria's order has `delivered: false` too, so result3 should be:
["Anna owes 120€", "Maria owes 85€"]

</details>

---

## Practice Question 6: Loops

Look at these three pieces of code that try to do the same thing - find the first negative number:

```javascript
// Version A
const numbers = [5, 12, -3, 8, -7, 2];
let firstNegative = null;

for (let i = 0; i < numbers.length; i++) {
  if (numbers[i] < 0) {
    firstNegative = numbers[i];
  }
}
console.log(firstNegative);

// Version B
const numbers = [5, 12, -3, 8, -7, 2];
let firstNegative = null;

for (let i = 0; i < numbers.length; i++) {
  if (numbers[i] < 0) {
    firstNegative = numbers[i];
    break;
  }
}
console.log(firstNegative);

// Version C
const numbers = [5, 12, -3, 8, -7, 2];
let firstNegative = null;

numbers.forEach(num => {
  if (num < 0 && firstNegative === null) {
    firstNegative = num;
  }
});
console.log(firstNegative);
```

**Part A:** What does Version A print? Is this correct for finding the FIRST negative?

**Part B:** What does Version B print? How does `break` change the behavior?

**Part C:** Version C also prints -3, but why is it less efficient than Version B?

<details>
<summary>Answer</summary>

**A:** Version A prints `-7`. This is NOT correct for finding the first negative.

The loop keeps going and overwrites `firstNegative` every time it finds a negative number. It ends up with the LAST negative, not the first.

**B:** Version B prints `-3`. The `break` statement stops the loop immediately when it finds the first negative number.

This is correct - once we find -3, we stop looking. We never even check -7.

**C:** Version C prints `-3` and gets the correct answer, but it's inefficient because:
- `forEach` cannot be stopped with `break` - it always processes every element
- Even after finding -3, it still checks 8, -7, and 2
- The `&& firstNegative === null` check prevents overwriting, but the loop still runs unnecessarily

Version B is better because it stops immediately when done.

</details>

---

## Practice Question 7: Objects

What does each `console.log` print? If any would cause an error, explain why.

```javascript
const user = {
  name: "Matti",
  address: {
    city: "Helsinki",
    street: "Mannerheimintie 1"
  },
  hobbies: ["coding", "gaming"]
};

// A
console.log(user.name);

// B
console.log(user.address.city);

// C
console.log(user.hobbies[0]);

// D
console.log(user.phone);

// E
console.log(user.phone.number);

// F
console.log(user.phone?.number);
```

<details>
<summary>Answer</summary>

**A:** `"Matti"` - Direct property access.

**B:** `"Helsinki"` - Nested object access: first get `address`, then get `city` from that.

**C:** `"coding"` - `hobbies` is an array, `[0]` gets the first element.

**D:** `undefined` - The property `phone` doesn't exist on the object. JavaScript returns `undefined` for missing properties (not an error).

**E:** **ERROR!** - `user.phone` is `undefined`, and you can't access `.number` on `undefined`. This crashes with "Cannot read property 'number' of undefined".

**F:** `undefined` - The `?.` is optional chaining. It checks if `phone` exists first. Since it doesn't, it returns `undefined` instead of crashing.

**Key concept:** Accessing a missing property returns `undefined`. But accessing a property OF `undefined` causes an error. Optional chaining (`?.`) prevents this.

</details>

---

## Practice Question 8: Data Transformation

Read this code and answer the questions:

```javascript
const products = [
  { name: "Laptop", price: 999, category: "electronics" },
  { name: "Coffee", price: 5, category: "food" },
  { name: "Phone", price: 699, category: "electronics" },
  { name: "Bread", price: 3, category: "food" },
  { name: "Tablet", price: 449, category: "electronics" }
];

const expensiveElectronics = products
  .filter(p => p.category === "electronics")
  .filter(p => p.price > 500)
  .map(p => p.name)
  .sort();

console.log(expensiveElectronics);
```

**Part A:** What does this code print? Trace through each step.

**Part B:** The two `.filter()` calls could be combined into one. How would you write it?

**Part C:** If we removed `.sort()`, what would the output be and why would the order be different?

<details>
<summary>Answer</summary>

**A:** Prints `["Laptop", "Phone"]`

Step by step:
1. First `filter`: keeps only electronics → [Laptop, Phone, Tablet objects]
2. Second `filter`: keeps only price > 500 → [Laptop (999), Phone (699)]
3. `map`: extracts just names → ["Laptop", "Phone"]
4. `sort`: alphabetically sorts → ["Laptop", "Phone"] (already alphabetical by coincidence)

**B:** Combined filter:
```javascript
.filter(p => p.category === "electronics" && p.price > 500)
```
Both conditions must be true, so use `&&` to combine them.

**C:** Without `.sort()`, the output would be `["Laptop", "Phone"]` - the same in this case!

But that's just coincidence. Without sort, items stay in their original array order. If Phone came before Laptop in the original array, the output would be `["Phone", "Laptop"]`.

</details>

---

## Practice Question 9: Debugging

This code has several bugs. Find at least 4 problems and explain what's wrong with each:

```javascript
function calculateAverage(numbers) {
  let total;

  for (let i = 0; i <= numbers.length; i++) {
    total = total + numbers[i];
  }

  const average = total / numbers.length;

  if (numbers.length = 0) {
    return "Cannot calculate average of empty array";
  }

  return average;
}

const grades = [80, 90, 85];
console.log(calculateAverage(grades));
```

For each bug: What's wrong? What problem does it cause? How do you fix it?

<details>
<summary>Answer</summary>

**Bug 1: `total` is not initialized**
- `let total;` means `total` is `undefined`
- `undefined + 80` = `NaN` (Not a Number)
- Fix: `let total = 0;`

**Bug 2: Loop goes one too far**
- `i <= numbers.length` should be `i < numbers.length`
- Arrays are 0-indexed, so a 3-item array has indexes 0, 1, 2
- `numbers[3]` is `undefined`, which breaks the calculation
- Fix: `i < numbers.length`

**Bug 3: Assignment instead of comparison**
- `if (numbers.length = 0)` ASSIGNS 0 to length, doesn't compare
- This actually changes the array and always evaluates as falsy
- Fix: `if (numbers.length === 0)`

**Bug 4: Empty array check happens too late**
- We calculate `total / numbers.length` BEFORE checking if the array is empty
- If array is empty, we get `0 / 0` = `NaN` before the check runs
- Fix: Move the empty check to the BEGINNING of the function

**Bug 5: Division by zero isn't handled properly**
- Even with the check moved up, the check uses `=` not `===`
- Fix both: move check to top AND use `===`

</details>

---

## Practice Question 10: Understanding a System

Read this library book system code and answer the questions:

```javascript
const library = {
  books: [
    { id: 1, title: "JavaScript Basics", available: true },
    { id: 2, title: "CSS Guide", available: false },
    { id: 3, title: "HTML Handbook", available: true }
  ],

  borrowBook(bookId) {
    const book = this.books.find(b => b.id === bookId);
    if (book && book.available) {
      book.available = false;
      return "You borrowed: " + book.title;
    }
    return "Book not available";
  },

  returnBook(bookId) {
    const book = this.books.find(b => b.id === bookId);
    if (book) {
      book.available = true;
      return "Returned: " + book.title;
    }
    return "Book not found";
  },

  getAvailableBooks() {
    return this.books.filter(b => b.available);
  }
};
```

**Part A:** What does `library.borrowBook(2)` return? Explain why.

**Part B:** What does `library.borrowBook(1)` return? After this call, what would `library.getAvailableBooks()` return?

**Part C:** There's a logical issue with `returnBook`. What happens if someone returns a book that was never borrowed (already `available: true`)? Is this a problem?

**Part D:** What happens if you call `library.borrowBook(99)`? Trace through the code.

<details>
<summary>Answer</summary>

**A:** Returns `"Book not available"`

Book with id 2 ("CSS Guide") exists, but `available: false`. The condition `book && book.available` is false because `book.available` is false.

**B:** Returns `"You borrowed: JavaScript Basics"`

After this:
- Book 1's `available` becomes `false`
- `getAvailableBooks()` returns only the HTML Handbook (id 3) - the only book with `available: true`

**C:** If you "return" a book that was never borrowed:
- `find` finds the book
- `book.available = true` sets it to true (it was already true)
- Returns "Returned: [title]"

This isn't necessarily a bug - it doesn't break anything. But it might be misleading to say "Returned" when nothing really changed. A more robust system might check if `available` is already true and return a different message.

**D:** `library.borrowBook(99)` returns `"Book not available"`

Step by step:
1. `find(b => b.id === 99)` - no book has id 99
2. `find` returns `undefined` when nothing matches
3. `book` is `undefined`
4. `if (book && book.available)` - `book` is falsy (`undefined`), so the whole condition is false
5. Skip to return `"Book not available"`

Note: The message is slightly misleading - the book doesn't exist vs. not available are different situations.

</details>

---

## How Did You Do?

The key concepts tested:

1. **Type coercion** - How JavaScript converts between types automatically
2. **Truthy/falsy values** - What counts as true or false in conditions
3. **Condition order matters** - First matching condition wins
4. **Scope** - Local vs global variables, shadowing
5. **Array methods** - What filter, map do to data (not memorizing syntax)
6. **Loop control** - When and why to stop early
7. **Object access** - Nested properties, handling missing data
8. **Method chaining** - Following data through transformations
9. **Common bugs** - Recognizing typical JavaScript mistakes
10. **Reading code** - Understanding what existing code does

---

*Practice test for: JavaScript Fundamentals (Lessons 1-10)*