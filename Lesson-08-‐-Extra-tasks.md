# JavaScript Objects - Practice Tasks

These 10 tasks will help you practice working with objects in JavaScript. Each task builds on what you learned before. Run all code in your browser's console (press F12 to open it).

---

## Task 1: Create Your First Object (Easy)

**Goal:** Create an object that represents yourself.

Create a `student` object with these properties:
- `name` (your name)
- `age` (your age)
- `city` (where you live)

Then print a greeting using the object's properties.

**Expected output:**
```
Hello! My name is Matti, I'm 25 years old, and I live in Helsinki.
```

<details>
<summary>Hint</summary>

```javascript
const student = {
  name: "...",
  age: ...,
  city: "..."
};

console.log("Hello! My name is " + student.name + "...");
// Or use template literals:
console.log(`Hello! My name is ${student.name}...`);
```
</details>

<details>
<summary>Solution</summary>

```javascript
const student = {
  name: "Matti",
  age: 25,
  city: "Helsinki"
};

console.log(`Hello! My name is ${student.name}, I'm ${student.age} years old, and I live in ${student.city}.`);
```
</details>

---

## Task 2: Access and Modify Properties (Easy)

**Goal:** Practice reading and changing object properties.

1. Create a `product` object with:
   - `name`: "Coffee"
   - `price`: 4.50
   - `inStock`: true

2. Print the product name and price
3. The price increases by 0.50 - update it
4. The product sells out - update `inStock` to `false`
5. Print the updated object

**Expected output:**
```
Coffee costs 4.5€
New price: 5€
{ name: "Coffee", price: 5, inStock: false }
```

<details>
<summary>Hint</summary>

```javascript
// Change a property like this:
product.price = product.price + 0.50;
// Or shorter:
product.price += 0.50;
```
</details>

<details>
<summary>Solution</summary>

```javascript
const product = {
  name: "Coffee",
  price: 4.50,
  inStock: true
};

console.log(`${product.name} costs ${product.price}€`);

product.price += 0.50;
console.log(`New price: ${product.price}€`);

product.inStock = false;
console.log(product);
```
</details>

---

## Task 3: Nested Objects (Easy-Medium)

**Goal:** Work with objects inside objects.

Create a `user` object with:
- `username`: "matti_v"
- `email`: "matti@example.com"
- `address` (an object with):
  - `street`: "Mannerheimintie 1"
  - `city`: "Helsinki"
  - `postalCode`: "00100"

Print the user's full address on one line.

**Expected output:**
```
Matti's address: Mannerheimintie 1, 00100 Helsinki
```

<details>
<summary>Hint</summary>

```javascript
// Access nested properties with dot notation:
user.address.city
```
</details>

<details>
<summary>Solution</summary>

```javascript
const user = {
  username: "matti_v",
  email: "matti@example.com",
  address: {
    street: "Mannerheimintie 1",
    city: "Helsinki",
    postalCode: "00100"
  }
};

console.log(`Matti's address: ${user.address.street}, ${user.address.postalCode} ${user.address.city}`);
```
</details>

---

## Task 4: Array of Objects (Medium)

**Goal:** Work with a collection of similar objects.

Create an array called `books` with 3 book objects. Each book has:
- `title`
- `author`
- `year`
- `isRead` (boolean)

Then:
1. Print all book titles
2. Find and print books you haven't read yet

**Expected output:**
```
All books:
- The Hobbit
- 1984
- Brave New World

Books I haven't read:
- 1984
```

<details>
<summary>Hint</summary>

```javascript
// Loop through array:
books.forEach(book => {
  console.log(book.title);
});

// Filter array:
const unreadBooks = books.filter(book => book.isRead === false);
```
</details>

<details>
<summary>Solution</summary>

```javascript
const books = [
  { title: "The Hobbit", author: "J.R.R. Tolkien", year: 1937, isRead: true },
  { title: "1984", author: "George Orwell", year: 1949, isRead: false },
  { title: "Brave New World", author: "Aldous Huxley", year: 1932, isRead: true }
];

console.log("All books:");
books.forEach(book => {
  console.log(`- ${book.title}`);
});

console.log("\nBooks I haven't read:");
const unreadBooks = books.filter(book => !book.isRead);
unreadBooks.forEach(book => {
  console.log(`- ${book.title}`);
});
```
</details>

---

## Task 5: Object Destructuring (Medium)

**Goal:** Extract values from objects using destructuring.

Given this weather data:

```javascript
const weather = {
  city: "Helsinki",
  temperature: 18,
  humidity: 65,
  wind: {
    speed: 12,
    direction: "SW"
  },
  conditions: "Partly cloudy"
};
```

1. Use destructuring to extract `city`, `temperature`, and `conditions` into variables
2. Use nested destructuring to extract wind `speed`
3. Print a weather report using these variables

**Expected output:**
```
Weather in Helsinki: 18°C, Partly cloudy, Wind: 12 km/h
```

<details>
<summary>Hint</summary>

```javascript
// Basic destructuring:
const { city, temperature } = weather;

// Nested destructuring:
const { wind: { speed } } = weather;
```
</details>

<details>
<summary>Solution</summary>

```javascript
const weather = {
  city: "Helsinki",
  temperature: 18,
  humidity: 65,
  wind: {
    speed: 12,
    direction: "SW"
  },
  conditions: "Partly cloudy"
};

const { city, temperature, conditions } = weather;
const { wind: { speed } } = weather;

console.log(`Weather in ${city}: ${temperature}°C, ${conditions}, Wind: ${speed} km/h`);
```
</details>

---

## Task 6: Object Methods (Medium)

**Goal:** Add functions to objects.

Create a `bankAccount` object with:
- `owner`: "Matti Virtanen"
- `balance`: 1000
- `deposit(amount)`: adds money and prints new balance
- `withdraw(amount)`: removes money if enough balance, otherwise prints error
- `getStatement()`: prints owner and current balance

Test all three methods.

**Expected output:**
```
Deposited 500€. New balance: 1500€
Withdrew 200€. New balance: 1300€
Cannot withdraw 2000€. Insufficient funds. Balance: 1300€
Account holder: Matti Virtanen | Balance: 1300€
```

<details>
<summary>Hint</summary>

```javascript
const bankAccount = {
  balance: 1000,
  deposit(amount) {
    this.balance += amount;
    // this.balance refers to the object's balance property
  }
};
```
</details>

<details>
<summary>Solution</summary>

```javascript
const bankAccount = {
  owner: "Matti Virtanen",
  balance: 1000,

  deposit(amount) {
    this.balance += amount;
    console.log(`Deposited ${amount}€. New balance: ${this.balance}€`);
  },

  withdraw(amount) {
    if (amount <= this.balance) {
      this.balance -= amount;
      console.log(`Withdrew ${amount}€. New balance: ${this.balance}€`);
    } else {
      console.log(`Cannot withdraw ${amount}€. Insufficient funds. Balance: ${this.balance}€`);
    }
  },

  getStatement() {
    console.log(`Account holder: ${this.owner} | Balance: ${this.balance}€`);
  }
};

bankAccount.deposit(500);
bankAccount.withdraw(200);
bankAccount.withdraw(2000);
bankAccount.getStatement();
```
</details>

---

## Task 7: Building Objects Dynamically (Medium-Hard)

**Goal:** Create objects based on conditions.

Write a function `createPerson(firstName, lastName, birthYear, email)` that:
1. Creates and returns a person object
2. Calculates `age` from `birthYear`
3. Creates a `fullName` property from first and last name
4. Only includes `email` if it was provided (not undefined)

Test with:
```javascript
const person1 = createPerson("Matti", "Virtanen", 1995, "matti@example.com");
const person2 = createPerson("Anna", "Korhonen", 2000);
```

**Expected output:**
```
{ fullName: "Matti Virtanen", age: 30, birthYear: 1995, email: "matti@example.com" }
{ fullName: "Anna Korhonen", age: 25, birthYear: 2000 }
```
(Note: age depends on current year)

<details>
<summary>Hint</summary>

```javascript
function createPerson(firstName, lastName, birthYear, email) {
  const currentYear = new Date().getFullYear();

  const person = {
    fullName: firstName + " " + lastName,
    // ... more properties
  };

  // Only add email if provided
  if (email) {
    person.email = email;
  }

  return person;
}
```
</details>

<details>
<summary>Solution</summary>

```javascript
function createPerson(firstName, lastName, birthYear, email) {
  const currentYear = new Date().getFullYear();

  const person = {
    fullName: `${firstName} ${lastName}`,
    age: currentYear - birthYear,
    birthYear: birthYear
  };

  if (email) {
    person.email = email;
  }

  return person;
}

const person1 = createPerson("Matti", "Virtanen", 1995, "matti@example.com");
const person2 = createPerson("Anna", "Korhonen", 2000);

console.log(person1);
console.log(person2);
```
</details>

---

## Task 8: Transform Array of Objects (Hard)

**Goal:** Process and transform data using map, filter, and reduce.

Given this order data:

```javascript
const orders = [
  { id: 1, product: "Laptop", price: 999, quantity: 1, status: "delivered" },
  { id: 2, product: "Mouse", price: 29, quantity: 2, status: "delivered" },
  { id: 3, product: "Keyboard", price: 89, quantity: 1, status: "pending" },
  { id: 4, product: "Monitor", price: 349, quantity: 1, status: "delivered" },
  { id: 5, product: "Headphones", price: 149, quantity: 1, status: "cancelled" }
];
```

1. Calculate the total value of all **delivered** orders (price × quantity)
2. Create an array of just the product names from delivered orders
3. Find the most expensive single item ordered

**Expected output:**
```
Total delivered value: 1406€
Delivered products: ["Laptop", "Mouse", "Monitor"]
Most expensive item: Laptop (999€)
```

<details>
<summary>Hint</summary>

```javascript
// Filter delivered orders:
const delivered = orders.filter(order => order.status === "delivered");

// Sum with reduce:
const total = delivered.reduce((sum, order) => sum + (order.price * order.quantity), 0);

// Get names with map:
const names = delivered.map(order => order.product);

// Find max with reduce:
const mostExpensive = orders.reduce((max, order) =>
  order.price > max.price ? order : max
);
```
</details>

<details>
<summary>Solution</summary>

```javascript
const orders = [
  { id: 1, product: "Laptop", price: 999, quantity: 1, status: "delivered" },
  { id: 2, product: "Mouse", price: 29, quantity: 2, status: "delivered" },
  { id: 3, product: "Keyboard", price: 89, quantity: 1, status: "pending" },
  { id: 4, product: "Monitor", price: 349, quantity: 1, status: "delivered" },
  { id: 5, product: "Headphones", price: 149, quantity: 1, status: "cancelled" }
];

// 1. Total value of delivered orders
const deliveredOrders = orders.filter(order => order.status === "delivered");
const totalValue = deliveredOrders.reduce((sum, order) => {
  return sum + (order.price * order.quantity);
}, 0);
console.log(`Total delivered value: ${totalValue}€`);

// 2. Product names from delivered orders
const deliveredProducts = deliveredOrders.map(order => order.product);
console.log(`Delivered products: ${JSON.stringify(deliveredProducts)}`);

// 3. Most expensive item
const mostExpensive = orders.reduce((max, order) => {
  return order.price > max.price ? order : max;
});
console.log(`Most expensive item: ${mostExpensive.product} (${mostExpensive.price}€)`);
```
</details>

---

## Task 9: Object Spread and Copying (Hard)

**Goal:** Copy and merge objects correctly.

Given this user object:

```javascript
const user = {
  id: 1,
  name: "Matti",
  settings: {
    theme: "dark",
    language: "fi",
    notifications: true
  }
};
```

1. Create a copy of `user` called `updatedUser` with name changed to "Matti Virtanen"
2. Create another copy called `userWithNewSettings` where settings.theme is "light" (without modifying the original!)
3. Merge the user with additional data: `{ email: "matti@example.com", role: "admin" }`
4. Verify the original `user` object is unchanged

**Expected output:**
```
updatedUser: { id: 1, name: "Matti Virtanen", settings: {...} }
userWithNewSettings settings: { theme: "light", language: "fi", notifications: true }
merged: { id: 1, name: "Matti", settings: {...}, email: "matti@example.com", role: "admin" }
Original user name: Matti
Original theme: dark
```

<details>
<summary>Hint</summary>

```javascript
// Shallow copy with spread:
const copy = { ...original };

// Copy and change property:
const updated = { ...original, name: "new name" };

// For nested objects, you need to spread the nested object too:
const deepCopy = {
  ...original,
  settings: { ...original.settings, theme: "light" }
};
```
</details>

<details>
<summary>Solution</summary>

```javascript
const user = {
  id: 1,
  name: "Matti",
  settings: {
    theme: "dark",
    language: "fi",
    notifications: true
  }
};

// 1. Copy with name changed
const updatedUser = { ...user, name: "Matti Virtanen" };
console.log("updatedUser:", updatedUser);

// 2. Copy with nested settings changed (deep copy of settings)
const userWithNewSettings = {
  ...user,
  settings: { ...user.settings, theme: "light" }
};
console.log("userWithNewSettings settings:", userWithNewSettings.settings);

// 3. Merge with additional data
const merged = { ...user, email: "matti@example.com", role: "admin" };
console.log("merged:", merged);

// 4. Verify original unchanged
console.log("Original user name:", user.name);
console.log("Original theme:", user.settings.theme);
```
</details>

---

## Task 10: Building a Mini App with TypeScript (Hardest)

**Goal:** Combine everything you've learned and add basic TypeScript types.

Create a simple task manager with these requirements:

1. Define a `Task` interface with:
   - `id`: number
   - `title`: string
   - `completed`: boolean
   - `priority`: "low" | "medium" | "high"
   - `dueDate?`: string (optional)

2. Create a `TaskManager` object with:
   - `tasks`: an empty array to store tasks
   - `addTask(title, priority, dueDate?)`: creates and adds a new task
   - `completeTask(id)`: marks a task as completed
   - `getTasksByPriority(priority)`: returns filtered tasks
   - `getSummary()`: returns object with counts of total, completed, and pending tasks

3. Test by adding 3 tasks, completing one, and getting the summary

**Note:** You can run this in the TypeScript Playground (https://www.typescriptlang.org/play) or just write it as JavaScript if TypeScript isn't set up.

**Expected output:**
```
Added: Buy groceries (high priority)
Added: Read book (low priority)
Added: Call mom (medium priority, due: 2024-01-15)
Completed task: Buy groceries
High priority tasks: []
Summary: { total: 3, completed: 1, pending: 2 }
```

<details>
<summary>Hint</summary>

```typescript
interface Task {
  id: number;
  title: string;
  // ... more properties
}

const taskManager = {
  tasks: [] as Task[],  // TypeScript: array of Task objects
  nextId: 1,

  addTask(title: string, priority: "low" | "medium" | "high", dueDate?: string) {
    const task: Task = {
      id: this.nextId++,
      title,
      // ... more properties
    };
    this.tasks.push(task);
  }
};
```
</details>

<details>
<summary>Solution</summary>

```typescript
// Define the Task type
interface Task {
  id: number;
  title: string;
  completed: boolean;
  priority: "low" | "medium" | "high";
  dueDate?: string;
}

// Task Manager object
const taskManager = {
  tasks: [] as Task[],
  nextId: 1,

  addTask(title: string, priority: "low" | "medium" | "high", dueDate?: string): void {
    const task: Task = {
      id: this.nextId++,
      title,
      completed: false,
      priority
    };

    if (dueDate) {
      task.dueDate = dueDate;
    }

    this.tasks.push(task);

    const dueDateInfo = dueDate ? `, due: ${dueDate}` : "";
    console.log(`Added: ${title} (${priority} priority${dueDateInfo})`);
  },

  completeTask(id: number): void {
    const task = this.tasks.find(t => t.id === id);
    if (task) {
      task.completed = true;
      console.log(`Completed task: ${task.title}`);
    } else {
      console.log(`Task ${id} not found`);
    }
  },

  getTasksByPriority(priority: "low" | "medium" | "high"): Task[] {
    return this.tasks.filter(task => task.priority === priority && !task.completed);
  },

  getSummary(): { total: number; completed: number; pending: number } {
    const completed = this.tasks.filter(t => t.completed).length;
    return {
      total: this.tasks.length,
      completed,
      pending: this.tasks.length - completed
    };
  }
};

// Test the task manager
taskManager.addTask("Buy groceries", "high");
taskManager.addTask("Read book", "low");
taskManager.addTask("Call mom", "medium", "2024-01-15");

taskManager.completeTask(1);

console.log("High priority tasks:", taskManager.getTasksByPriority("high"));
console.log("Summary:", taskManager.getSummary());
```

**Plain JavaScript version (without types):**

```javascript
const taskManager = {
  tasks: [],
  nextId: 1,

  addTask(title, priority, dueDate) {
    const task = {
      id: this.nextId++,
      title,
      completed: false,
      priority
    };

    if (dueDate) {
      task.dueDate = dueDate;
    }

    this.tasks.push(task);

    const dueDateInfo = dueDate ? `, due: ${dueDate}` : "";
    console.log(`Added: ${title} (${priority} priority${dueDateInfo})`);
  },

  completeTask(id) {
    const task = this.tasks.find(t => t.id === id);
    if (task) {
      task.completed = true;
      console.log(`Completed task: ${task.title}`);
    } else {
      console.log(`Task ${id} not found`);
    }
  },

  getTasksByPriority(priority) {
    return this.tasks.filter(task => task.priority === priority && !task.completed);
  },

  getSummary() {
    const completed = this.tasks.filter(t => t.completed).length;
    return {
      total: this.tasks.length,
      completed,
      pending: this.tasks.length - completed
    };
  }
};

// Test
taskManager.addTask("Buy groceries", "high");
taskManager.addTask("Read book", "low");
taskManager.addTask("Call mom", "medium", "2024-01-15");
taskManager.completeTask(1);
console.log("High priority tasks:", taskManager.getTasksByPriority("high"));
console.log("Summary:", taskManager.getSummary());
```
</details>

---

## Summary of Skills Practiced

| Task | Skills |
|------|--------|
| 1 | Creating objects, accessing properties |
| 2 | Modifying properties, printing objects |
| 3 | Nested objects, dot notation |
| 4 | Arrays of objects, forEach, filter |
| 5 | Destructuring, nested destructuring |
| 6 | Object methods, `this` keyword |
| 7 | Dynamic object creation, conditional properties |
| 8 | map, filter, reduce with objects |
| 9 | Spread operator, shallow/deep copying |
| 10 | TypeScript interfaces, combining all concepts |

---

Good luck! Start with Task 1 and work your way up. Don't skip ahead - each task builds on the previous ones.