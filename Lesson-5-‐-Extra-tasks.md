Here are **5 extra function exercises for Lesson 05**, using **earlier use cases** (BMI, access logic, multiples, points, checkout) but now **rewritten to require functions**. Each task is **harder than the previous**. ([[agadev.fi](https://www.agadev.fi/learn/javascript/lesson-05.html)][1])

No code included — only instructions + expected console output + operator hints.

---

## Exercise 7 — BMI as a Function

### Task

Create a function that takes:

* `weightKg`
* `heightM`

The function must:

1. Calculate BMI
   **Formula:** `BMI = weight / (height × height)`
2. Return the BMI number

Then create a second function that takes the BMI number and returns the category text:

* `"Underweight"` if BMI < 18.5
* `"Normal"` if BMI is 18.5 to 24.9
* `"Overweight"` if BMI ≥ 25

### Output requirements (console)

Print exactly these 2 lines:

* `BMI: <number>`
* `Category: <Underweight / Normal / Overweight>`

### Operator hints

* `function`
* `return`
* `* /`
* `< >= &&`
* `()`

---

## Exercise 8 — Access Permission as a Function

### Task

Create a function `canAccess(...)` that takes 4 inputs:

* `isLoggedIn` (boolean)
* `isAdmin` (boolean)
* `isPremium` (boolean)
* `hasFreePass` (boolean)

Rules (same as earlier, but now inside a function):
Access is allowed if:

* user is logged in AND (admin OR premium)
* OR user has a free pass

The function must return `true` or `false`.

### Output requirements (console)

Print exactly:

* `Can access system: <true or false>`

### Operator hints

* `function`
* `return`
* `&& ||`
* `()`

---

## Exercise 9 — Grade Evaluation as a Function

### Task

Create a function that evaluates a student’s grade.

The function must take **one input**:

* `score` (number from 0 to 100)

### Rules

The function must return a **text value** based on the score:

* If score is **90 or higher** → `"Excellent"`
* If score is **70–89** → `"Good"`
* If score is **50–69** → `"Pass"`
* If score is **below 50** → `"Fail"`

If the score is **outside 0–100**, return:

* `"Invalid score"`

### Output requirements (console)

Print exactly:

* `Score: <number>`
* `Result: <Excellent / Good / Pass / Fail / Invalid score>`

Only **one** result must be printed.

### Operator hints

* `function`
* `return`
* `>=`
* `<`
* `&&`
* `if ()`
* `else if ()`
* `else`
* `()`

---

## Exercise 10 — Points Updates Using Functions (harder)

### Task

You start with `points`.

Create **separate functions** for each action:

1. `addBonus(points, bonus)` → returns updated points
2. `doublePoints(points)` → returns updated points
3. `applyPenalty(points, penalty)` → returns updated points
4. `addOne(points)` → returns updated points
5. `halfPoints(points)` → returns updated points
6. `removeOne(points)` → returns updated points

Then apply them **in order** and print the points after each step.

### Output requirements (console)

You must print **6 lines**, after each update:

* `Points: <number>`

### Operator hints

* `function`
* `return`
* `+ - * /`
* (Optional) `+= -= *= /=`
* `()`

---

## Exercise 11 — Checkout Calculator with Multiple Functions (hardest)

### Task

Build a small “checkout system” using functions. Use earlier checkout rules, but split into functions.

Create these functions:

1. `calculateSubtotal(price, quantity)` → returns subtotal
   Formula: `price × quantity`
2. `calculateTax(subtotal, taxRate)` → returns tax
   Formula: `subtotal × taxRate`
3. `isFreeShipping(totalBeforeDiscount, isPremiumMember)` → returns boolean
   Rule: free shipping if `total >= 50 OR isPremiumMember`
4. `isDiscountApplied(quantity, totalBeforeDiscount)` → returns boolean
   Rule: discount if `quantity >= 5 AND total >= 40`
5. `calculateFinalTotal(totalBeforeDiscount, discountApplied)` → returns final total
   Rule: if discountApplied, subtract **10%** of totalBeforeDiscount

Finally, call the functions and print the results.

### Output requirements (console)

Print exactly these lines:

* `Subtotal: <number>`
* `Tax: <number>`
* `Total before discount: <number>`
* `Free shipping: <true or false>`
* `Discount applied: <true or false>`
* `Final total: <number>`

### Operator hints

* `function`
* `return`
* `* + - /`
* `>=`
* `&& ||`
* `if ()` (or ternary `? :`)
* `()`

---

