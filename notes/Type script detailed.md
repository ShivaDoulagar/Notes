# Introduction to TypeScript

## What is TypeScript?

TypeScript is a programming language developed by Microsoft.

- It is a **superset of JavaScript**
- Adds:
  - Data types
  - Static typing
  - Classes
  - Interfaces
  - Modules
- Provides a server-side programming-like experience
- Cannot run directly in the browser

### Compilation Process

```
TypeScript (.ts) → TypeScript Compiler (tsc) → JavaScript (.js)
```

---

## JavaScript vs TypeScript

### JavaScript Features
- Variables
- Operators
- Control Statements
- DOM Manipulation
- String & Date Functions
- Validations
- Objects

### TypeScript Adds
- Strong Data Types
- Classes
- Interfaces
- Modules
- Advanced tooling

---

## TypeScript Data Types

### 1. number
- Represents all numeric values (integer and floating point)

```ts
let num: number = 10;
let price: number = 10.25;
```

---

### 2. string
- Represents text (Unicode characters)

```ts
let name: string = "Alice";
```

---

### 3. boolean
- Represents true or false values

```ts
let isActive: boolean = true;
```

---

### 4. any
- Can hold any type of value

```ts
let data: any = 10;
data = "Hello";
data = true;
```

---

## Object Literals

### What is an Object?

An object:
- Represents a real-world entity
- Contains:
  - **Properties** (data)
  - **Methods** (functions)

### Example

```ts
let car = {
  carModel: "BMW 5 Series",
  carColor: "White",
  carPrice: 50000,

  start: () => {},
  changeGear: () => {},
  stop: () => {}
};
```

---

## Classes

### What is a Class?

A class is a blueprint for creating objects.

- Defines common properties and methods

### Syntax

```ts
class ClassName {
  property: datatype = value;

  method(param1: datatype): returnType {
    // logic
  }
}
```

### Creating Object

```ts
let obj = new ClassName();
```

---

## Constructors

### What is a Constructor?

- Special method called automatically when object is created
- Used to initialize properties
- Name must be `constructor`
- Cannot return a value

### Example

```ts
class Person {
  name: string;
  age: number;

  constructor(name: string, age: number) {
    this.name = name;
    this.age = age;
  }
}
```

---

## Array of Objects

```ts
class Person {
  name: string;
}

let people: Person[] = [
  new Person(),
  new Person()
];
```

---

## Inheritance

### Parent Class

```ts
class Parent {
  parentProperty: string;

  parentMethod() {}
}
```

### Child Class

```ts
class Child extends Parent {
  childProperty: string;

  childMethod() {}
}
```

### Features
- Child gets:
  - Its own properties/methods
  - Parent’s properties/methods

---

## Access Modifiers

Defines accessibility of class members.

| Modifier   | Same Class | Child Class | Other Class |
|------------|------------|-------------|-------------|
| public     | Yes        | Yes         | Yes         |
| private    | Yes        | No          | No          |
| protected  | Yes        | Yes         | No          |

---

## Interfaces

### What is an Interface?

- Blueprint of a class
- Contains method and property declarations
- No implementation

### Syntax

```ts
interface Person {
  name: string;
  getDetails(): string;
}
```

### Implementation

```ts
class Employee implements Person {
  name: string;

  getDetails(): string {
    return this.name;
  }
}
```

---

## Modules

### What is a Module?

A module is a file that exports and imports code.

---

### Export (ModuleA.ts)

```ts
export class MyClass {}
```

---

### Import (ModuleB.ts)

```ts
import { MyClass } from "./ModuleA";

let obj: MyClass;
```

---

## Quick Summary

- TypeScript extends JavaScript with strong typing
- Requires compilation to JavaScript
- Supports OOP concepts:
  - Classes
  - Inheritance
  - Interfaces
- Improves maintainability and scalability