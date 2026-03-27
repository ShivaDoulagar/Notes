
at code level it is same as js but with typechecking

js + data types

- Type script adds static typing to the js
- Typescript code does not run directly 
- `ts `--> `js` --> `browser` or `node` 


> catches errors at runtime rather than compile time
> makes code more readable and self documenting
> supports modern js features


## comparison b/w typescript and JavaScript
js 
```js
function(a,b){
	return a+b
}
```

ts:
```ts
function(a: number,b:number):number{
	return a+b
}
```

---

## Type Script datatypes

there are 3 data types
1. var  (old days function scoped)
2. let  (block level scoped & reasign)
3. const (cannot be redeclared)

same as js 

---

### Data types
1. number - `all numbers`.
2. string - `sequence of char`.
3. Boolean  - `true/false`.
4. `any - can be any data type disable typechecking in ts` no type safety  here.
5.  unknown - forces to check the data time first know the data type then use its functions.
6. void - absence of return value
7. undefined - not assigned
8. null - no value


### type inference 
type script automatically assigns the type is called as type inference.


### Union Types
if type can be one or more then Union is used.
```ts
let response: string | number; //both can be used;
```

eg: form handling
```ts
let username: string | null ; //string when data is entered or null when cleared
```


### Arrays

in ts there are two types to store the array
1. ```ts
   let prods: number[] = [1,2,3,4,5,6];
   ```
2. ```ts
   let marks: Array<number> = [1,2,4,5,6]
   ```

#### array methods
- `push` - used to add element
- `length` - know the no of elements in array
-  `map` - transform values 
- `filter` - use to filter the array based on the condition 



map - 
```ts
let marks: number[] = [1,2,3,4,5,6]
const new_marks = marks.map((item)=>{
	item = (item/100)*100;
})
```

filter -
```ts
let prices = [122,3,4345,6,77,88]
let filted_prods = prices.filter(price=>{
	price > 1000
})
```

find -
```ts
let prices = [122,3,4345,6,77,88]
let find_prod = prices.find(price=>{
	price > 1000
})
```

reduce -
```ts 
let prices: number[] = [122,3,4345,6,77,88]
let total_price = prices.reduce((total,price)=>{
	return total+ price
},0// initial value)
```

foreach-

```ts
let prices = [122,3,4345,6,77,88]
prices.foreach(price => {
	console.log("this product")
})
```

//these 3 returns booliean
some-

```ts
let prices = [122,3,4345,6,77,88]
prices.some(price => {
	price > 100
})
```


every-

```ts
let prices = [122,3,4345,6,77,88]
prices.every(price => {
	price > 100
})
```

includes-

```ts
let prices = [122,3,4345,6,77,88]
prices.includes(100)
```


index of-

```ts
let prices = [122,3,4345,6,77,88]
prices.indexof(122)
```


sort-

```ts
let prices = [122,3,4345,6,77,88]
prices.sort((a,b)=>a-b)
```

---


# Tuples in TypeScript

## What is a Tuple?
A **tuple** is a special type of array in TypeScript where:
- The number of elements is fixed
- The type of each element is known and defined

👉 Unlike normal arrays, tuples allow **different data types at specific positions**

## Syntax

```ts
let tupleName: [type1, type2, type3];
```

### Example
```ts
let user: [string, number];
user = ["Alice", 25];
```

---

## Accessing Tuple Elements

```ts
let user: [string, number] = ["Alice", 25];

console.log(user[0]); // "Alice"
console.log(user[1]); // 25
```

---

## Tuple with Multiple Types

```ts
let person: [string, number, boolean];

person = ["John", 30, true];
```

---

## Optional Elements in Tuple

```ts
let user: [string, number?];

user = ["Alice"];        // ✅ valid
user = ["Bob", 25];      // ✅ valid
```

---

## Readonly Tuples

```ts
let point: readonly [number, number] = [10, 20];

// point[0] = 15 ❌ Error (readonly)
```

---

## Tuple with Named Elements (TypeScript 4+)

```ts
let user: [name: string, age: number];

user = ["Alice", 25];
```

---

## Tuple with Rest Elements

```ts
let data: [string, ...number[]];

data = ["Numbers", 1, 2, 3, 4];
```

---

## Tuple Methods

Although tuples are fixed, they still support some array methods:

```ts
let user: [string, number] = ["Alice", 25];

user.push(30);  // ⚠️ Allowed (but not recommended)
```

⚠️ This can break tuple structure, so use carefully.

---

## Destructuring Tuples

```ts
let user: [string, number] = ["Alice", 25];

let [name, age] = user;

console.log(name); // Alice
console.log(age);  // 25
```

---

## Use Cases of Tuples

- Representing fixed data structures
- Returning multiple values from functions
- Storing heterogeneous data

### Example: Function Returning Tuple

```ts
function getUser(): [string, number] {
  return ["Alice", 25];
}

let [name, age] = getUser();
```

---

## Tuples vs Arrays

| Feature        | Tuple                          | Array                     |
|----------------|--------------------------------|---------------------------|
| Length         | Fixed                          | Dynamic                   |
| Types          | Different types allowed        | Usually same type         |
| Order Matters  | Yes                            | No                        |

---

## Best Practices

- Use tuples for **fixed structure data**
- Avoid modifying tuples with `.push()`
- Use **named tuples** for better readability
- Prefer tuples when returning multiple values

---

## Quick Summary

- Tuples are **fixed-length typed arrays**
- Each position has a **specific type**
- Useful for **structured data**
- Supports optional, readonly, and rest elements

---

# Object Literals in JavaScript

## What is an Object Literal?

An **object literal** is a way to define an object in JavaScript using key-value pairs.

It is the most common way to create objects.
## Syntax

```js
let objectName = {
  key1: value1,
  key2: value2
};
```

### Example

```js
let user:{
	name:string,
	age:number
	isAdmin:booliean
} = {
  name: "Alice",
  age: 25,
  isAdmin: true
};
```

## Accessing Properties

### Dot Notation

```js
console.log(user.name); // Alice
```

### Bracket Notation

```js
console.log(user["age"]); // 25
```

## Adding Properties

```js
user.email = "alice@example.com";
```

## Updating Properties

```js
user.age = 26;
```


## Deleting Properties

```js
delete user.isAdmin;
```


## Methods in Object Literals

Objects can contain functions, called methods.

```js
let user = {
  name: "Alice",
  greet: function() {
    console.log("Hello");
  }
};

user.greet();
```


## Shorthand Property Names

When variable names match property names:

```js
let name = "Alice";
let age = 25;

let user = { name, age };
```

## Shorthand Method Syntax

```js
let user = {
  greet() {
    console.log("Hello");
  }
};
```

## Computed Property Names

```js
let key = "score";

let obj = {
  [key]: 100
};
```

## Nested Objects

```js
let user:{
	name:string,
	address{
		city:string,
		zip:number,
	}
} = {
  name: "Alice",
  address: {
    city: "Hyderabad",
    zip: 500001
  }
};
```

---

## Object Destructuring

```js
let user = {
  name: "Alice",
  age: 25
};

let { name, age } = user;
```

---

## Looping Through Object Properties

```js
for (let key in user) {
  console.log(key, user[key]);
}
```

---

## Checking Property Existence

```js
console.log("name" in user); // true
```

---

## Object.freeze()

Prevents modification

```js
Object.freeze(user);
```

---

## Object.seal()

Allows updating but not adding/removing

```js
Object.seal(user);
```

## Use Cases

- Represent structured data
- Store related properties and behavior
- Used in APIs and configurations


## Object Literal vs Constructor

| Feature        | Object Literal         | Constructor Function |
|----------------|----------------------|----------------------|
| Syntax         | Simple               | More verbose         |
| Use Case       | Single objects       | Multiple objects     |

---
# Type Aliases in TypeScript

## What is a Type Alias?

A **type alias** allows you to create a new name for an existing type.

It improves readability, reusability, and maintainability of code.

---

## Syntax

```ts
type AliasName = type;
```

### Example

```ts
type UserName = string;

let name: UserName = "Alice";
```

---

## Type Alias for Objects

```ts
type User = {
  name: string;
  age: number;
  isAdmin: boolean;
};

let user: User = {
  name: "Alice",
  age: 25,
  isAdmin: true
};
```

---

## Type Alias with Optional Properties

```ts
type User = {
  name: string;
  age?: number;
};
```

---

## Type Alias with Readonly Properties

```ts
type Point = {
  readonly x: number;
  readonly y: number;
};
```

---

## Type Alias for Functions

```ts
type Add = (a: number, b: number) => number;

const sum: Add = (a, b) => a + b;
```

---

## Union Types

Type aliases are commonly used with unions:

```ts
type Status = "success" | "error" | "loading";

let currentStatus: Status = "success";
```


## Intersection Types

```ts
type Person = {
  name: string;
};

type Employee = {
  id: number;
};

type Staff = Person & Employee;

let staff: Staff = {
  name: "Alice",
  id: 101
};
```

## Type Alias for Arrays

```ts
type Numbers = number[];

let nums: Numbers = [1, 2, 3];
```


## Nested Type Aliases

```ts
type Address = {
  city: string;
  zip: number;
};

type User = {
  name: string;
  address: Address;
};
```


## Using Type Alias with Tuples

```ts
type UserTuple = [string, number];

let user: UserTuple = ["Alice", 25];
```

## Type Aliases vs Interfaces

| Feature            | Type Alias                     | Interface                  |
|--------------------|--------------------------------|-----------------------------|
| Syntax             | Simple                         | Structured                  |
| Extending          | Uses `&` (intersection)        | Uses `extends`              |
| Use Case           | Flexible (unions, primitives)  | Object structure mainly     |
| Reopen/Extend      | Not allowed                    | Allowed                     |

---
# Rest and Spread Operators in TypeScript

## Introduction

TypeScript supports **rest (`...`)** and **spread (`...`)** operators.

Although they use the same syntax, their purpose is different:
- **Rest** → Collect multiple elements into one
- **Spread** → Expand elements into individual values

---

## Spread Operator

### What is Spread?

The **spread operator** expands arrays, objects, or iterable values into individual elements.

---

### Spread with Arrays

```ts
let arr1 = [1, 2, 3];
let arr2 = [4, 5, 6];

let combined = [...arr1, ...arr2];
```

---

### Spread with Objects

```ts
let user = { name: "Alice" };
let details = { age: 25 };

let merged = { ...user, ...details };
```

---

### Overriding Properties

```ts
let obj1 = { name: "Alice", age: 25 };
let obj2 = { age: 30 };

let result = { ...obj1, ...obj2 };
// age becomes 30
```

---

### Copying Arrays and Objects

```ts
let arr = [1, 2, 3];
let copyArr = [...arr];

let obj = { a: 1 };
let copyObj = { ...obj };
```

---

## Rest Operator

### What is Rest?

The **rest operator** collects multiple elements into a single variable.

---

### Rest in Function Parameters

```ts
function sum(...numbers: number[]): number {
  return numbers.reduce((total, n) => total + n, 0);
}
```

---

### Rest with Arrays (Destructuring)

```ts
let [first, ...rest] = [1, 2, 3, 4];

console.log(first); // 1
console.log(rest);  // [2, 3, 4]
```

---

### Rest with Objects (Destructuring)

```ts
let user = {
  name: "Alice",
  age: 25,
  city: "Hyderabad"
};

let { name, ...rest } = user;

console.log(name); // Alice
console.log(rest); // { age: 25, city: "Hyderabad" }
```

---

## Key Differences

| Feature        | Spread Operator                  | Rest Operator                     |
|----------------|----------------------------------|----------------------------------|
| Purpose        | Expands elements                | Collects elements                |
| Usage          | Arrays, objects, function calls | Function params, destructuring   |
| Position       | Anywhere                        | Must be last element             |

---

## TypeScript Features

### Typed Rest Parameters

```ts
function multiply(multiplier: number, ...values: number[]): number[] {
  return values.map(v => v * multiplier);
}
```

---

### Spread with Tuples

```ts
let tuple: [number, number] = [1, 2];

let newArr = [...tuple, 3];
```

---

## Use Cases

- Merging arrays and objects
- Copying data (immutability)
- Passing variable arguments to functions
- Extracting values using destructuring

---

## Best Practices

- Use spread for **immutability**
- Avoid deep copying issues (spread is shallow)
- Use rest for flexible function arguments
- Keep rest parameter at the end

---

## Quick Summary

- `...` acts as **spread** or **rest** depending on usage
- Spread expands values
- Rest collects values
- Widely used in modern TypeScript for cleaner and flexible code