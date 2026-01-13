## Exercise 7 — Free Shipping Decision

You are given:

* `total` (number)
* `isPremium` (boolean)

### Rules

* Free shipping if **total is at least 50** OR **isPremium is true**
* Otherwise no free shipping

### Output requirements (console)

Print exactly these 2 lines:

* `Total: <number>`
* `Free shipping: <true or false>`

### Operator hints

* `>=`
* `||`
* `if ()`
* `()`

---

## Exercise 8 — Login Result With Lock Rule

You are given:

* `username` (string)
* `password` (string)
* `failedAttempts` (number)

### Rules

1. If `failedAttempts` is **3 or more**, print **locked** (do NOT check username/password).
2. Otherwise, check credentials:

   * If username is `"admin"` AND password is `"1234"` → access granted
   * Else → access denied

### Output requirements (console)

Print exactly **one** of these:

* `Account locked`
* `Access granted`
* `Access denied`

### Operator hints

* `>=`
* `===`
* `&&`
* `if ()`
* `else`
* `()`

---

## Exercise 9 — Traffic Light Using switch (with default)

You are given:

* `light` (string) which can be `"red"`, `"yellow"`, `"green"`, or something else.

### Rules

Use a **switch statement**:

* `"red"` → `Stop`
* `"yellow"` → `Slow down`
* `"green"` → `Go`
* Any other value → `Invalid light`

### Output requirements (console)

Print exactly:

* `Light: <value>`
* `Action: <Stop / Slow down / Go / Invalid light>`

### Operator hints

* `switch ()`
* `case`
* `break`
* `default`

---

## Exercise 10 — Ticket Price With Nested Conditions

You are given:

* `age` (number)
* `isWeekend` (boolean)
* `hasStudentCard` (boolean)

### Rules (use nested `if` or clear logic)

1. Base ticket price:

   * age < 5 → price = 0
   * age 5–17 → price = 10
   * age 18–64 → price = 20
   * age 65+ → price = 15
2. Student discount:

   * If `hasStudentCard` is true AND age is between 18 and 25 (inclusive) → subtract 5 from price
3. Weekend fee:

   * If `isWeekend` is true AND price is not 0 → add 5

### Output requirements (console)

Print exactly these 4 lines:

* `Age: <number>`
* `Base price: <number>`
* `Final price: <number>`
* `Reason: <text>`

For `Reason`, print **one** of these exact texts:

* `Free ticket`
* `Normal ticket`
* `Student discount applied`
* `Weekend fee applied`
* `Student discount and weekend fee applied`

### Operator hints

* `<`
* `>=`
* `<=`
* `&&`
* `if ()`
* `else if ()`
* `else`
* `()`

---

## Exercise 11 — Number Classification (Hardest)

You are given:

* `n` (number)

### Rules

You must print:

1. Whether `n` is:

   * `Negative`, `Zero`, or `Positive`
2. Whether `n` is:

   * `Even` or `Odd`
3. A special message:

   * If `n` is divisible by **3 and 5** → print `FizzBuzz`
   * Else if divisible by **3** → print `Fizz`
   * Else if divisible by **5** → print `Buzz`
   * Else → print `None`

### Output requirements (console)

Print exactly these 4 lines:

* `Number: <number>`
* `Sign: <Negative / Zero / Positive>`
* `Parity: <Even / Odd>`
* `FizzBuzz: <FizzBuzz / Fizz / Buzz / None>`

### Operator hints

* `>`
* `<`
* `===`
* `%`
* `&&`
* `else if ()`
* `if ()`
* `()`
