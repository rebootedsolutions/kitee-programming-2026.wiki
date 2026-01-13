## Exercise 6 – BMI Classification

You are given:

* Weight (kg)
* Height (meters)

### Task

1. Calculate **BMI**
   **Formula:**
   BMI = weight / (height × height)
2. Decide which category the BMI belongs to.

### Output requirements (console)

Print **all** of the following:

* `BMI: <number>`
* `Underweight: <true or false>`
* `Normal weight: <true or false>`
* `Overweight: <true or false>`

Only **one** category must be `true`.

### Operator hints

* `*`
* `/`
* `<`
* `>=`
* `&&`
* `()`

---

## Exercise 7 – Next Multiple of 5

You are given one number.

### Task

Find the **next number divisible by 5**.

* If the number is already divisible by 5, keep it unchanged.

### Output requirements (console)

Print:

* `Original number: <number>`
* `Next multiple of 5: <number>`

### Operator hints

* `%`
* `!==`
* `+`
* `()`
* `if ()`

---

## Exercise 8 – Access Permission Logic

Access is allowed if:

* User is logged in **AND** (admin **OR** premium)
* OR the user has a free pass

### Task

Decide if access is allowed.

### Output requirements (console)

Print:

* `Can access system: <true or false>`

### Operator hints

* `&&`
* `||`
* `()`

---

## Exercise 9 – Points System Updates

A player starts with a number of points.

### Task

Apply the changes **one by one**:

1. Add bonus points
2. Multiply points
3. Subtract penalty
4. Increase by 1
5. Divide by 2
6. Decrease by 1

### Output requirements (console)

After **each step**, print:

* `Points: <number>`

(6 outputs total)

### Operator hints

* `+=`
* `-=`
* `*=`
* `/=`
* `++`
* `--`

---

## Exercise 10 – Online Store Checkout Logic (Hardest)

You are given:

* Price (excl. tax)
* Quantity
* Tax rate (25.5%)
* Shipping costs: 5€
* Premium member status
* Premium member discount 5%

### Task

Calculate all required values using the rules.

### Output requirements (console)

Print:

* `Subtotal (before tax): <number>`
* `Tax: <number>`
* `Total before discount: <number>`
* `Free shipping: <true or false>`
* `Shipping costs: <number>`
* `Discount applied: <true or false>`
* `Discount: <number>`
* `Final total: <number>`

### Operator hints

* `*`
* `+`
* `>=`
* `&&`
* `||`
* `()`
* `if ()`

---

## ✅ Student reminders

* Use **console output** for all answers
* Text must match **exactly**
* Focus on **logic**, not formatting
* Errors are normal — try, test, fix