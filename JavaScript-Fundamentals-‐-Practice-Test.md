# JavaScript Fundamentals - Practice Test

**Purpose:** Practice questions to prepare for the JavaScript Fundamentals Assessment (Lessons 1-10).

**Instructions:**
- Work through these questions at your own pace
- Try to answer without looking at the hints first
- Check your understanding with the provided answers
- These questions are similar in style to the actual assessment

---

## Practice Question 1: Variables and Data Types

Look at this code:

```javascript
let score = "100";
let bonus = 25;
let finalScore = score + bonus;
let doubled = score * 2;
```

**Part A:** What is the value of `finalScore`? Explain why.

**Part B:** What is the value of `doubled`? Explain why this is different from Part A.

**Part C:** How would you ensure `finalScore` correctly adds the numbers to get 125?

<details>
<summary>Hint</summary>
Think about how JavaScript handles + vs * with strings and numbers.
</details>

<details>
<summary>Answer</summary>

**A:** `finalScore` = "10025" (string). The `+` operator with a string performs concatenation, converting 25 to "25".

**B:** `doubled` = 200 (number). The `*` operator only works with numbers, so JavaScript coerces "100" to 100.

**C:** Fix the root cause - `score` should be a number, not a string. Remove the quotes:
```javascript
let score = 100;  // not "100"
```
The problem isn't in how we calculate `finalScore` - the problem is that `score` was defined incorrectly in the first place.

</details>

---

## Practice Question 2: Comparison and Logic

Explain what each expression evaluates to and why:

```javascript
// Expression A
0 === false

// Expression B
0 == false

// Expression C
null === undefined

// Expression D
"10" > "9"
```

<details>
<summary>Hint</summary>
Remember: === checks type AND value. String comparison is alphabetical (character by character).
</details>

<details>
<summary>Answer</summary>

**A:** `false` - Strict equality: 0 is a number, false is a boolean. Different types = false.

**B:** `true` - Loose equality: false is coerced to 0, then 0 == 0 is true.

**C:** `false` - Strict equality: null and undefined are different types.

**D:** `false` - String comparison is character-by-character. "1" (char code 49) is less than "9" (char code 57), so "10" < "9".

</details>

---

## Practice Question 3: Conditional Thinking

A shipping cost calculator has these rules:
- Orders under 20€: 5€ shipping
- Orders 20€-49.99€: 3€ shipping
- Orders 50€-99.99€: 2€ shipping
- Orders 100€ or more: Free shipping
- Premium members always get free shipping regardless of order amount

**Part A:** You have variables `orderTotal` (number) and `isPremium` (boolean). Describe how you would structure the conditional logic. What should you check first?

**Part B:** Why is the order of conditions important here?

<details>
<summary>Hint</summary>
Think about which condition, if true, makes all other conditions irrelevant.
</details>

<details>
<summary>Answer</summary>

**A:** Check `isPremium` first - if true, return 0 immediately. Then check from highest to lowest threshold:
```
if isPremium → 0
else if orderTotal >= 100 → 0
else if orderTotal >= 50 → 2
else if orderTotal >= 20 → 3
else → 5
```

**B:** Order matters because:
1. Premium check should come first (overrides everything)
2. Checking from highest threshold down means you only need one comparison per condition (>= 100, >= 50, >= 20)
3. If you checked lowest first, you'd need range checks (>= 20 AND < 50)

</details>

---

## Practice Question 4: Functions - Understanding Scope

Look at this code:

```javascript
let message = "Hello";

function greet(name) {
  let message = "Hi";
  return message + ", " + name + "!";
}

function shout(name) {
  return message + ", " + name.toUpperCase() + "!";
}

console.log(greet("Anna"));
console.log(shout("Anna"));
console.log(message);
```

**Part A:** What do the three `console.log` statements print?

**Part B:** Explain why `greet` and `shout` produce different greetings even though both reference `message`.

<details>
<summary>Hint</summary>
One function creates a local variable, one uses the global variable.
</details>

<details>
<summary>Answer</summary>

**A:**
- `greet("Anna")` → "Hi, Anna!"
- `shout("Anna")` → "Hello, ANNA!"
- `message` → "Hello"

**B:**
- `greet` declares `let message = "Hi"` inside the function, creating a LOCAL variable that shadows the global one
- `shout` has no local `message`, so it uses the GLOBAL `message` ("Hello")
- The global `message` remains unchanged because `greet` never modifies it

</details>

---

## Practice Question 5: Arrays - Choosing the Right Method

You have an array of students:

```javascript
const students = [
  { name: "Matti", grade: 85, passed: true },
  { name: "Anna", grade: 92, passed: true },
  { name: "Pekka", grade: 58, passed: false },
  { name: "Maria", grade: 78, passed: true }
];
```

For each task, explain which array method(s) you would use and describe your approach:

**A:** Get a list of all student names

**B:** Find all students who passed with a grade above 80

**C:** Calculate the average grade of all students

<details>
<summary>Hint</summary>
map transforms, filter selects, reduce calculates a single value from many.
</details>

<details>
<summary>Answer</summary>

**A:** Use `map()` - transforms each student object to just their name:
`students.map(s => s.name)` → ["Matti", "Anna", "Pekka", "Maria"]

**B:** Use `filter()` - selects students matching both conditions:
`students.filter(s => s.passed && s.grade > 80)` → [Matti, Anna objects]

**C:** Use `reduce()` to sum all grades, then divide by length:
```javascript
const sum = students.reduce((total, s) => total + s.grade, 0);
const average = sum / students.length;
```

</details>

---

## Practice Question 6: Loop Selection

Which type of loop would you choose for each scenario? Explain why.

**Scenario A:** Count down from 10 to 1, then print "Liftoff!"

**Scenario B:** Process items in a queue until the queue is empty

**Scenario C:** Double every number in an array

**Scenario D:** Search through users to find one with a specific email, then stop

<details>
<summary>Hint</summary>
Consider: Do you know how many iterations? Do you need to stop early? Are you transforming data?
</details>

<details>
<summary>Answer</summary>

**A:** `for` loop - known count (10 iterations), counting down:
`for (let i = 10; i >= 1; i--)`

**B:** `while` loop - unknown iterations, condition-based:
`while (queue.length > 0)`

**C:** `map()` method (or `forEach` if modifying in place) - transforming each element:
`numbers.map(n => n * 2)`

**D:** `for` loop with `break`, or `find()` method - need early exit:
`users.find(u => u.email === targetEmail)`

</details>

---

## Practice Question 7: Objects - Reading Complex Data

Given this data structure:

```javascript
const school = {
  name: "Helsinki High",
  classes: [
    {
      id: "A1",
      teacher: { name: "Ms. Smith", subject: "Math" },
      students: ["Matti", "Anna", "Pekka"]
    },
    {
      id: "B2",
      teacher: { name: "Mr. Jones", subject: "English" },
      students: ["Maria", "Ville"]
    }
  ],
  address: {
    street: "Koulukatu 1",
    city: "Helsinki"
  }
};
```

**Part A:** How would you access the street address?

**Part B:** How would you access the first student in class A1?

**Part C:** A class might not have a teacher assigned yet. How would you safely access the teacher's name without causing an error?

<details>
<summary>Hint</summary>
Use bracket notation for arrays, dot notation for objects. Optional chaining (?.) handles missing properties.
</details>

<details>
<summary>Answer</summary>

**A:** `school.address.street` → "Koulukatu 1"

**B:** `school.classes[0].students[0]` → "Matti"

**C:** Optional chaining: `school.classes[0].teacher?.name`
Or with check: `school.classes[0].teacher && school.classes[0].teacher.name`

</details>

---

## Practice Question 8: Data Transformation Approach

You have this event data:

```javascript
const events = [
  { id: 1, name: "Concert", date: "2024-03-15", tickets: 150, category: "music" },
  { id: 2, name: "Workshop", date: "2024-02-20", tickets: 25, category: "education" },
  { id: 3, name: "Festival", date: "2024-04-01", tickets: 500, category: "music" },
  { id: 4, name: "Seminar", date: "2024-03-10", tickets: 0, category: "education" }
];
```

**Task:** Create a list showing:
1. Only events with available tickets (tickets > 0)
2. Only music events
3. Formatted as: "Concert - 150 tickets"
4. Sorted by number of tickets (most first)

Describe your step-by-step approach. Which methods would you use and in what order?

<details>
<summary>Hint</summary>
Think about: What should you filter out first? When does sorting make the most sense?
</details>

<details>
<summary>Answer</summary>

**Step-by-step approach:**

1. **Filter** for tickets > 0 (removes Seminar)
2. **Filter** for category === "music" (keeps only music events)
3. **Sort** by tickets descending (highest first)
4. **Map** to create the formatted strings

```
events
  .filter(e => e.tickets > 0)
  .filter(e => e.category === "music")
  .sort((a, b) => b.tickets - a.tickets)
  .map(e => `${e.name} - ${e.tickets} tickets`)
```

Result: ["Festival - 500 tickets", "Concert - 150 tickets"]

**Note:** The two filters could be combined: `.filter(e => e.tickets > 0 && e.category === "music")`

</details>

---

## Practice Question 9: Debugging - Find the Problems

This code has several bugs. Identify at least 4 problems and explain how to fix each:

```javascript
function findAverage(numbers) {
  let sum = 0;

  for (let i = 1; i <= numbers.length; i++) {
    sum += numbers[i];
  }

  const average = sum / numbers.length;

  if (numbers.length = 0) {
    return "No numbers provided";
  }

  return average;
}

const grades = [80, 90, 85];
console.log(findAverage(grades));
console.log(findAverage([]));
```

<details>
<summary>Hint</summary>
Look at: loop boundaries, assignment vs comparison, order of operations, edge cases.
</details>

<details>
<summary>Answer</summary>

**Bug 1: Loop starts at 1 instead of 0**
- `let i = 1` skips the first element (index 0)
- Fix: `let i = 0`

**Bug 2: Loop condition uses <=**
- `i <= numbers.length` accesses one element past the end (undefined)
- Fix: `i < numbers.length`

**Bug 3: Assignment instead of comparison**
- `if (numbers.length = 0)` ASSIGNS 0 to length instead of comparing
- Fix: `if (numbers.length === 0)`

**Bug 4: Empty array check comes too late**
- Division by zero happens before the check
- Fix: Move the empty check to the beginning of the function

**Bug 5: Division by zero not handled**
- If array is empty, `sum / numbers.length` = `0 / 0` = NaN
- Fix: Check for empty array first and return early

</details>

---

## Practice Question 10: Design a Solution

**Scenario:** You're building a simple task manager that:

1. Stores tasks with: id, title, completed (boolean), priority ("low", "medium", "high")
2. Can add new tasks
3. Can mark a task as completed
4. Can delete a task
5. Can show all incomplete tasks
6. Can show tasks filtered by priority

**Your task:** Describe how you would structure this system.

Consider:
- How would you store the tasks?
- How would the `addTask` function work?
- How would `markCompleted` find and update the right task?
- Which array method is best for `getTasksByPriority`?
- What edge cases should you handle?

<details>
<summary>Hint</summary>
Think about: unique IDs, finding items by ID, filtering criteria.
</details>

<details>
<summary>Answer</summary>

**Data Structure:**
Array of task objects:
```javascript
const tasks = [
  { id: 1, title: "Learn JavaScript", completed: false, priority: "high" }
];
let nextId = 2; // Track next available ID
```

**addTask function:**
1. Create new task object with nextId, given title, completed: false, given priority
2. Push to tasks array
3. Increment nextId
4. Return the new task (so caller has the ID)

**markCompleted function:**
1. Find task by ID using `find()`: `tasks.find(t => t.id === taskId)`
2. If not found, return error/false
3. If already completed, could warn or just proceed
4. Set `task.completed = true`
5. Return success

**getTasksByPriority function:**
Use `filter()`: `tasks.filter(t => t.priority === priority)`

**Edge cases to handle:**
- Adding task with empty title
- Marking non-existent task as completed
- Deleting non-existent task
- Getting tasks when list is empty
- Invalid priority value

</details>

---

## How Did You Do?

After completing this practice test:

- **8-10 questions answered correctly:** You're well-prepared for the assessment!
- **5-7 questions:** Review the topics where you struggled
- **Under 5:** Revisit lessons 1-10 before attempting the assessment

**Key topics to review if needed:**
- Type coercion (Questions 1, 2)
- Conditional logic and order (Question 3)
- Scope and variable shadowing (Question 4)
- Array methods: map, filter, reduce (Questions 5, 8)
- Loop selection (Question 6)
- Object access and optional chaining (Question 7)
- Common JavaScript bugs (Question 9)
- Structuring solutions (Question 10)

---

*Practice test for: JavaScript Fundamentals (Lessons 1-10)*