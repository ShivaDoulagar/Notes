

## What is JSON?
JSON (JavaScript Object Notation) is a lightweight data format used to store and exchange data. It is easy for humans to read and write, and easy for machines to parse and generate.

---

## Why use JSON?
- Used for communication between frontend and backend
- Lightweight and fast
- Language-independent
- Easy to convert into JavaScript objects

---

## JSON Example
```json
{
  "name": "Shiva",
  "age": 21,
  "isStudent": true
}
```


## JSON.stringify()

`JSON.stringify()` is used to convert a JavaScript object into a JSON string.

```js
const user = {  
  name: "Shiva",  
  age: 21  
};  
  
const jsonString = JSON.stringify(user);  
  
console.log(jsonString);  
// {"name":"Shiva","age":21}
```
---

## JSON.parse()

`JSON.parse()` is used to convert a JSON string into a JavaScript object.

```js
const jsonString = '{"name":"Shiva","age":21}';  
  
const obj = JSON.parse(jsonString);  
  
console.log(obj.name);  
// Shiva
```





## Object.keys()

`Object.keys()` is a method used to get all the keys (property names) of an object. It returns the keys as an array.

---

## Syntax
```js
Object.keys(object)
```

```js
const user = {
  name: "Shiva",
  age: 21,
  isStudent: true
};

const keys = Object.keys(user);

console.log(keys);
// ["name", "age", "isStudent"]
```