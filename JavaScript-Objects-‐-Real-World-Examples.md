# JavaScript Objects - Real World Examples

These examples come from **Sotapolku**, a real Finnish history project that tracks war veterans and their service records. Each example demonstrates a concept from Lesson 8.

When you're learning to code, it's easy to wonder "when would I actually use this?" These examples show you exactly how professional developers use objects every day.

---

## A Note About TypeScript

**You're learning JavaScript. Some examples below use TypeScript. Don't worry!**

Many real projects use TypeScript instead of plain JavaScript. TypeScript is just JavaScript with extra "type annotations" that help catch bugs. You can ignore the TypeScript parts and focus on the JavaScript concepts - they work the same way.

### What is TypeScript?

TypeScript = JavaScript + type checking

Think of it like spell-check for code. JavaScript lets you write anything:

```javascript
// JavaScript - no complaints, but might crash later
let age = "twenty";  // Oops, should be a number!
age = age + 5;       // "twenty5" - not what we wanted!
```

TypeScript warns you about mistakes before you run the code:

```typescript
// TypeScript - catches the mistake immediately
let age: number = "twenty";  // ✗ Error: "twenty" is not a number
```

### TypeScript Syntax You'll See in Examples

Here's a quick guide to the TypeScript-specific syntax. **You don't need to memorize this** - just know what it means when you see it.

#### 1. Type annotations (`: string`, `: number`, etc.)

These tell TypeScript what type of value a variable should hold.

```typescript
// TypeScript
let name: string = "Matti";
let age: number = 30;
let isActive: boolean = true;

// Same thing in plain JavaScript (no types)
let name = "Matti";
let age = 30;
let isActive = true;
```

#### 2. Optional properties (`?`)

A question mark means "this property might not exist."

```typescript
// TypeScript - firstName might be missing
interface Person {
  id: string;
  firstName?: string;  // Optional
}

// In plain JavaScript, you just handle it when accessing
const person = { id: "1" };  // No firstName
console.log(person.firstName);  // undefined (not an error)
```

#### 3. Arrays (`string[]`, `number[]`)

Square brackets after a type mean "array of this type."

```typescript
// TypeScript
let names: string[] = ["Matti", "Anna", "Pekka"];
let ages: number[] = [30, 25, 40];

// Plain JavaScript
let names = ["Matti", "Anna", "Pekka"];
let ages = [30, 25, 40];
```

---

## Interface vs Type vs Class - What's the Difference?

You'll see these three keywords in TypeScript code. Here's what each one does:

### `interface` - A Description (Blueprint)

An interface describes what an object should look like. It's like a form template - it says "an object of this type must have these fields."

```typescript
// Interface = description only, no actual code runs
interface Person {
  name: string;
  age: number;
}

// Now we can create objects that match this description
const matti: Person = { name: "Matti", age: 30 };
```

**Key point:** Interfaces only exist in TypeScript. They disappear completely when your code runs in the browser. They're just for checking your code while you write it.

### `type` - Also a Description (Slightly Different)

`type` is very similar to `interface`. For beginners, they do almost the same thing.

```typescript
// Type = also a description
type Person = {
  name: string;
  age: number;
};

// Works the same way
const matti: Person = { name: "Matti", age: 30 };
```

**When to use which?**
- `interface` - for describing objects (most common)
- `type` - for more complex types, unions, etc.
- For beginners: just pick one and be consistent. Most projects use `interface` for objects.

### `class` - A Factory (Creates Real Objects)

A class is different - it's actual JavaScript code that runs. It's like a factory that creates objects.

```javascript
// Class = real code that runs
class Person {
  constructor(name, age) {
    this.name = name;
    this.age = age;
  }

  introduce() {
    console.log(`Hi, I'm ${this.name}`);
  }
}

// Create actual objects using the class
const matti = new Person("Matti", 30);
matti.introduce();  // "Hi, I'm Matti"
```

**Key point:** Classes exist in both JavaScript AND TypeScript. They create real objects with real methods that run.

### Summary: interface/type vs class

| | `interface` / `type` | `class` |
|--|--|--|
| What is it? | A description | A factory |
| Creates objects? | No | Yes (with `new`) |
| Has methods that run? | No | Yes |
| Exists at runtime? | No (TypeScript only) | Yes |
| Use for | Describing data shapes | Creating objects with behavior |

---

## Other Things You Might Not Recognize

### `async` / `await`

These keywords handle operations that take time (like loading data from a server).

```javascript
// Without async/await - harder to read
fetch('/api/persons')
  .then(response => response.json())
  .then(data => console.log(data));

// With async/await - reads like normal code
async function getPersons() {
  const response = await fetch('/api/persons');
  const data = await response.json();
  console.log(data);
}
```

**Simple explanation:** `await` means "wait for this to finish before continuing."

### Arrow functions (`=>`)

A shorter way to write functions.

```javascript
// Traditional function
function add(a, b) {
  return a + b;
}

// Arrow function - same thing, shorter
const add = (a, b) => a + b;

// Arrow function with body
const add = (a, b) => {
  return a + b;
};
```

### Template literals (backticks)

Strings with `` ` `` instead of `"` or `'` can include variables.

```javascript
const name = "Matti";
const age = 30;

// Old way - concatenation
console.log("Hello, " + name + "! You are " + age + " years old.");

// Template literal - cleaner
console.log(`Hello, ${name}! You are ${age} years old.`);
```

### `const` vs `let`

Both declare variables, but:
- `const` = cannot be reassigned (use by default)
- `let` = can be reassigned

```javascript
const name = "Matti";
name = "Anna";  // ✗ Error! const cannot be reassigned

let age = 30;
age = 31;  // ✓ OK, let can be reassigned
```

---

## Now Let's Look at Real Examples!

The following examples come from the Sotapolku project. Focus on the **JavaScript object concepts** - the TypeScript syntax is just extra safety that you can ignore for now.

---

## 1. Simple Object Literal

**What is it?**

An object literal is the simplest way to group related information together. Think of it like a form with labeled fields.

**Real example - Configuration file:**

```json
{
  "collection": "@nestjs/schematics",
  "sourceRoot": "src",
  "compilerOptions": {
    "deleteOutDir": true
  }
}
```

**Why do we use this?**

Imagine you have a project with 20 different settings. You could create 20 separate variables:

```javascript
// Bad approach - messy and hard to manage
const collection = "@nestjs/schematics";
const sourceRoot = "src";
const deleteOutDir = true;
```

But this gets messy fast. Instead, we group related settings into one object:

```javascript
// Good approach - organized and clear
const config = {
  collection: "@nestjs/schematics",
  sourceRoot: "src",
  compilerOptions: {
    deleteOutDir: true
  }
};
```

**Benefits:**
- All settings live in one place
- Easy to pass to functions (one parameter instead of twenty)
- Clear what belongs together
- Easy to save/load from files (JSON format)

---

## 2. Defining Object Structure with Interfaces

**What is it?**

In TypeScript, an interface is like a blueprint that describes what properties an object should have. It's a contract that says "any object of this type must have these fields."

**Real example - Person interface:**

```typescript
interface Person {
  id: string;
  firstName?: string;
  lastName?: string;
  birthDate?: string;
  deathDate?: string;
  gender?: string;
}
```

**Why do we use this?**

Without interfaces, you might accidentally make typos or forget required fields:

```javascript
// Without TypeScript - bugs waiting to happen
const person1 = { id: "1", firstName: "Matti", lastName: "Virtanen" };
const person2 = { id: "2", fristName: "Anna" };  // Typo! "fristName" instead of "firstName"
const person3 = { firstName: "Pekka" };  // Missing required "id" field!
```

With interfaces, TypeScript catches these mistakes before your code runs:

```typescript
// With TypeScript - errors caught immediately
interface Person {
  id: string;        // Required
  firstName?: string; // Optional (the ? means optional)
}

const person1: Person = { id: "1", firstName: "Matti" };  // ✓ OK
const person2: Person = { id: "2", fristName: "Anna" };   // ✗ Error: "fristName" doesn't exist
const person3: Person = { firstName: "Pekka" };           // ✗ Error: missing "id"
```

**Benefits:**
- Catch bugs before running code
- IDE shows you what properties are available (autocomplete)
- Documentation built into your code
- Easier teamwork - everyone knows what data looks like

---

## 3. Nested Objects

**What is it?**

Objects inside objects. When one piece of data naturally contains another piece of structured data.

**Real example - Person with location details:**

```typescript
interface PersonWithRelations {
  id: string;
  firstName?: string;
  lastName?: string;

  // Nested object for birth location
  birthMunicipality?: {
    id: string;
    name: string;
  };

  // Nested object for death location
  deathMunicipality?: {
    id: string;
    name: string;
  };
}
```

**Why do we use this?**

In Sotapolku, we track where people were born and died. We could store this as flat data:

```typescript
// Flat approach - gets confusing with many related fields
interface Person {
  id: string;
  firstName: string;
  birthMunicipalityId: string;
  birthMunicipalityName: string;
  deathMunicipalityId: string;
  deathMunicipalityName: string;
}
```

But this gets messy. What if municipalities had 10 properties each? You'd have 20 extra fields on Person!

Instead, we nest the municipality as its own object:

```typescript
// Nested approach - clean and organized
interface Person {
  id: string;
  firstName: string;
  birthMunicipality: {
    id: string;
    name: string;
  };
}

// Accessing the data
console.log(person.birthMunicipality.name);  // "Helsinki"
```

**Benefits:**
- Clear relationship between data (person HAS a municipality)
- Municipality can be reused elsewhere
- Easy to expand municipality without touching Person
- Matches how we think about the real world

---

## 4. Arrays of Objects

**What is it?**

A list where each item is an object with the same structure. Perfect for collections of similar things.

**Real example - Service records:**

```typescript
interface PersonService {
  id: string;
  startDate: string;
  endDate: string;
  unit?: {
    id: string;
    name: string;
  };
  war?: {
    id: string;
    name: string;
  };
  rank?: {
    id: string;
    name: string;
  };
}

// A person has an array of services
interface Person {
  id: string;
  name: string;
  services: PersonService[];  // Array of service objects
}
```

**Why do we use this?**

In Sotapolku, one person might have served in multiple units during different wars. A soldier could have:
- Served in Infantry Regiment 1 (1939-1940)
- Then transferred to Infantry Regiment 7 (1940-1941)
- Then promoted and moved to a staff position (1941-1944)

We can't store this as a single value - we need a list:

```typescript
const veteran = {
  id: "123",
  name: "Matti Virtanen",
  services: [
    {
      id: "s1",
      startDate: "1939-11-30",
      endDate: "1940-03-13",
      unit: { id: "u1", name: "Jalkaväkirykmentti 1" },
      war: { id: "w1", name: "Talvisota" }
    },
    {
      id: "s2",
      startDate: "1941-06-25",
      endDate: "1944-09-19",
      unit: { id: "u2", name: "Jalkaväkirykmentti 7" },
      war: { id: "w2", name: "Jatkosota" }
    }
  ]
};

// Loop through all services
veteran.services.forEach(service => {
  console.log(`Served in ${service.unit.name} during ${service.war.name}`);
});
```

**Benefits:**
- Handle one-to-many relationships (one person, many services)
- Each item has consistent structure
- Easy to loop through, filter, sort
- Can add/remove items dynamically

---

## 5. Object Destructuring with Default Values

**What is it?**

A shorthand way to extract values from an object into separate variables. You can also set default values for missing properties.

**Real example - Query parameters:**

```typescript
// The old way - repetitive and verbose
const page = query.page || 1;
const limit = query.limit || 20;
const search = query.search;
const lastName = query.lastName;
const firstName = query.firstName;

// The modern way - destructuring
const { page = 1, limit = 20, search, lastName, firstName } = query;
```

**Why do we use this?**

When users search for people in Sotapolku, they send search parameters. But not all parameters are required:

```typescript
// User might send any combination:
// { search: "Virtanen" }
// { firstName: "Matti", lastName: "Virtanen" }
// { search: "Virtanen", page: 2, limit: 50 }
// { } (empty - just get first page of everyone)

function searchPersons(query) {
  // Destructure with defaults
  const {
    page = 1,      // If not provided, use page 1
    limit = 20,    // If not provided, show 20 results
    search,        // Optional - might be undefined
    lastName,      // Optional
    firstName      // Optional
  } = query;

  // Now use these variables
  console.log(`Showing page ${page} with ${limit} results`);

  if (search) {
    console.log(`Searching for: ${search}`);
  }
}
```

**Benefits:**
- Cleaner, more readable code
- Default values in one place
- Less repetition
- Easy to see what parameters a function uses

---

## 6. Destructuring in React Components

**What is it?**

React components receive data through "props" (properties). Props come as a single object, and we destructure it to get the individual values.

**Real example - Detail panel component:**

```typescript
// Define what props the component expects
interface WarPathDetailPanelProps {
  warPath: WarPath;      // The data to display
  onClose: () => void;   // Function to call when closing
}

// Destructure props in the function parameter
function WarPathDetailPanel({ warPath, onClose }: WarPathDetailPanelProps) {
  return (
    <div className="panel">
      <h2>{warPath.name}</h2>
      <p>Started: {warPath.startDate}</p>
      <button onClick={onClose}>Close</button>
    </div>
  );
}

// Using the component
<WarPathDetailPanel
  warPath={selectedPath}
  onClose={() => setSelectedPath(null)}
/>
```

**Why do we use this?**

Without destructuring, you'd write `props.` everywhere:

```typescript
// Without destructuring - verbose
function WarPathDetailPanel(props) {
  return (
    <div>
      <h2>{props.warPath.name}</h2>
      <button onClick={props.onClose}>Close</button>
    </div>
  );
}

// With destructuring - cleaner
function WarPathDetailPanel({ warPath, onClose }) {
  return (
    <div>
      <h2>{warPath.name}</h2>
      <button onClick={onClose}>Close</button>
    </div>
  );
}
```

**Benefits:**
- Less typing (`warPath` instead of `props.warPath`)
- Clear what data the component needs
- Combined with TypeScript, catches missing props

---

## 7. Safe Property Access with Dot Notation

**What is it?**

When accessing nested properties, you must check if parent objects exist first. Otherwise, your code will crash.

**Real example - Displaying unit information:**

```typescript
// UNSAFE - will crash if warPath.unit is undefined
<p>{warPath.unit.name}</p>
// Error: Cannot read property 'name' of undefined

// SAFE - check before accessing
{warPath.unit && (
  <div>
    <p>{warPath.unit.name}</p>
    {warPath.unit.code && (
      <span>({warPath.unit.code})</span>
    )}
  </div>
)}
```

**Why do we use this?**

In Sotapolku, not every war path has a known unit. The data might look like:

```typescript
// Some paths have unit info
const path1 = {
  id: "1",
  name: "March to Viipuri",
  unit: { id: "u1", name: "JR 7", code: "JR7" }
};

// Some paths don't
const path2 = {
  id: "2",
  name: "Unknown movement",
  unit: undefined  // We don't know which unit
};
```

If you try to access `path2.unit.name`, JavaScript crashes because `undefined` has no properties.

**The solution - check first:**

```typescript
// Method 1: Logical AND (&&)
{warPath.unit && <p>{warPath.unit.name}</p>}

// Method 2: Optional chaining (?.)
<p>{warPath.unit?.name}</p>  // Returns undefined instead of crashing

// Method 3: With fallback value
<p>{warPath.unit?.name || "Unknown unit"}</p>
```

**Benefits:**
- Prevents runtime crashes
- Handles incomplete data gracefully
- Shows users meaningful content (or nothing) instead of errors

---

## 8. Building Objects Dynamically

**What is it?**

Creating an object and then adding more properties to it based on conditions.

**Real example - Database query options:**

```typescript
// Start with required properties
const include = {
  birthMunicipality: true,
  deathMunicipality: true,
};

// Add more properties if user requested them
if (includeServices) {
  include.services = {
    include: {
      unit: true,
      war: true,
      rank: true,
    },
    orderBy: { startDate: 'asc' },
  };
}

// Now use the object
const persons = await database.person.findMany({ include });
```

**Why do we use this?**

In Sotapolku, loading service records is expensive (lots of data). We only want to load them when the user specifically asks for them:

```typescript
// API endpoint: /api/persons?includeServices=true

async function getPersons(query) {
  const { includeServices } = query;

  // Always include basic relations
  const include = {
    birthMunicipality: true,
    deathMunicipality: true,
  };

  // Only include services if requested
  if (includeServices) {
    include.services = {
      include: { unit: true, war: true, rank: true },
      orderBy: { startDate: 'asc' },
    };
  }

  return database.person.findMany({ include });
}
```

**Benefits:**
- Build complex objects piece by piece
- Include only what's needed (better performance)
- Flexible - same code handles different scenarios
- Easier to read than one giant object with conditionals inside

---

## 9. Configuration Objects

**What is it?**

Passing an object with multiple options to configure how a library or function behaves.

**Real example - Map marker configuration:**

```typescript
const mapIcon = L.icon({
  iconUrl: "https://example.com/marker-icon.png",
  iconSize: [25, 41],      // Width and height in pixels
  iconAnchor: [12, 41],    // Point that corresponds to marker's location
  popupAnchor: [1, -34],   // Where popups appear relative to icon
  shadowSize: [41, 41],
});
```

**Why do we use this?**

Sotapolku shows war paths on a map using the Leaflet library. Without configuration objects, function calls would be unreadable:

```javascript
// Without config object - what do these numbers mean?!
const icon = createIcon("marker.png", 25, 41, 12, 41, 1, -34, 41, 41);

// With config object - self-documenting
const icon = L.icon({
  iconUrl: "marker.png",
  iconSize: [25, 41],
  iconAnchor: [12, 41],
  popupAnchor: [1, -34],
  shadowSize: [41, 41],
});
```

**Real-world variations:**

```typescript
// Default marker
const defaultIcon = L.icon({
  iconUrl: "marker-blue.png",
  iconSize: [25, 41],
});

// Selected marker - slightly larger
const selectedIcon = L.icon({
  iconUrl: "marker-red.png",
  iconSize: [30, 49],  // Bigger to stand out
  className: "selected-marker",  // For CSS styling
});
```

**Benefits:**
- Clear what each value means (named parameters)
- Order doesn't matter
- Easy to omit optional settings
- Self-documenting code

---

## 10. Returning Objects from Functions

**What is it?**

Functions that return an object containing multiple related values.

**Real example - Paginated API response:**

```typescript
async function getPersons(query) {
  const { page = 1, limit = 20 } = query;

  // Get the data
  const data = await database.person.findMany({
    skip: (page - 1) * limit,
    take: limit,
  });

  // Get total count for pagination
  const total = await database.person.count();

  // Return object with data AND metadata
  return {
    data: data,
    meta: {
      total: total,
      page: page,
      limit: limit,
      totalPages: Math.ceil(total / limit),
    },
  };
}
```

**Why do we use this?**

When you search Sotapolku, you don't just need the list of people - you also need to know:
- How many total results exist
- What page you're on
- How many pages there are

We could return just the array and force the caller to make extra requests:

```typescript
// Bad approach - multiple calls needed
const persons = await getPersons(query);        // Get data
const total = await countPersons(query);        // Another call for count
const page = query.page || 1;                   // Calculate page info manually
const totalPages = Math.ceil(total / limit);    // More manual work
```

Instead, we return everything in one structured response:

```typescript
// Good approach - everything in one response
const response = await getPersons(query);

console.log(response.data);           // Array of persons
console.log(response.meta.total);     // 1523
console.log(response.meta.page);      // 1
console.log(response.meta.totalPages); // 77

// Easy to use in UI
<p>Showing page {response.meta.page} of {response.meta.totalPages}</p>
<p>Total results: {response.meta.total}</p>
```

**Benefits:**
- Return multiple related values together
- Standard pattern for APIs (data + metadata)
- Single function call gets everything needed
- Easy to extend with more metadata later

---

## 11. Object Methods with `this`

**What is it?**

In classes, `this` refers to the current object instance. Methods use `this` to access other properties and methods of the same object.

**Real example - Service class:**

```typescript
class MunicipalitiesService {
  // Constructor stores the database connection
  constructor(private database) {}

  // Method that uses this.database
  async findAll(query) {
    const { page = 1, limit = 20, search } = query;

    // 'this.database' refers to the database stored in constructor
    const data = await this.database.municipality.findMany({
      where: search ? { name: { contains: search } } : {},
      skip: (page - 1) * limit,
      take: limit,
      orderBy: { name: 'asc' },
    });

    const total = await this.database.municipality.count();

    return {
      data: data,
      meta: {
        total: total,
        page: page,
        limit: limit,
        totalPages: Math.ceil(total / limit),
      },
    };
  }

  // Another method - can also use this.database
  async findOne(id) {
    return this.database.municipality.findUnique({
      where: { id: id },
    });
  }
}
```

**Why do we use this?**

In Sotapolku's backend, we organize code into "services" - classes that handle operations for one type of data. The service needs access to the database, but we don't want to create a new connection for every method.

```typescript
// How it's used:
const service = new MunicipalitiesService(database);

// Both methods use the same database connection via 'this'
const allMunicipalities = await service.findAll({ page: 1 });
const helsinki = await service.findOne("helsinki-id");
```

**Understanding `this`:**

```typescript
class Person {
  constructor(name, age) {
    this.name = name;  // Store on this object
    this.age = age;
  }

  introduce() {
    // 'this' refers to the specific Person instance
    console.log(`Hi, I'm ${this.name} and I'm ${this.age} years old`);
  }

  haveBirthday() {
    this.age += 1;  // Modify this object's age
    console.log(`${this.name} is now ${this.age}!`);
  }
}

const matti = new Person("Matti", 30);
matti.introduce();    // "Hi, I'm Matti and I'm 30 years old"
matti.haveBirthday(); // "Matti is now 31!"

const anna = new Person("Anna", 25);
anna.introduce();     // "Hi, I'm Anna and I'm 25 years old"
// Each instance has its own 'this' with its own data
```

**Benefits:**
- Share data between methods (like database connection)
- Each instance has its own state
- Organize related functions together
- Foundation for object-oriented programming

---

## Summary

| Concept | What It Does | When to Use It |
|---------|--------------|----------------|
| Simple objects | Group related key-value pairs | Settings, configuration, user data |
| Interfaces | Define object structure | TypeScript projects, team collaboration |
| Nested objects | Objects inside objects | Related data (person → address) |
| Arrays of objects | Lists of similar items | Collections (users, products, records) |
| Destructuring | Extract values into variables | Function parameters, React props |
| Safe access | Check before accessing nested data | Optional/incomplete data |
| Dynamic building | Add properties conditionally | Query builders, flexible configs |
| Config objects | Pass named options to functions | Library configuration, API options |
| Return objects | Return multiple values from functions | API responses, complex results |
| `this` keyword | Access own properties in classes | Object-oriented programming |

---

## Key Takeaways

1. **Objects organize data** - Instead of loose variables, group related data together.

2. **Nesting reflects relationships** - If data belongs together in real life, nest it in your code.

3. **Arrays handle collections** - When something can have multiple items (orders, services, comments), use an array of objects.

4. **Destructuring saves typing** - Extract what you need in one line instead of many.

5. **Always check optional data** - Use `&&` or `?.` to avoid crashes from undefined values.

6. **Return objects for multiple values** - Functions can return rich, structured data.

7. **`this` connects class methods** - Shared state and behavior in one place.

---

*Examples from Sotapolku - A Finnish war history project tracking veterans and their service records*