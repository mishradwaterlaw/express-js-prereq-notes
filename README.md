# 🚀 Express.js Prerequisites Cheatsheet

This README is a summary of all the essential concepts you need to know before diving into Express.js.

---

## 📦 1. Core Modern JavaScript (ES6+)

### ✅ Arrow Functions
```js
const add = (a, b) => a + b;
```

### ✅ Destructuring
```js
const user = { id: 1, role: "admin" };
const { id, role } = user;
```

### ✅ Template Literals
```js
const name = "Zash", age = 19;
console.log(`${name} is ${age} years old.`);
```

### ✅ Spread Operator
```js
const a = [1, 2], b = [3, 4];
const result = [...a, ...b];  // [1, 2, 3, 4]
```

### ✅ Array Methods
```js
[1, 2, 3].map(n => n * 2);         // [2, 4, 6]
[1, 2, 3, 4].filter(n => n % 2);   // [1, 3]
```

---

## 🟢 2. Node.js Basics

### ✅ Basic Node.js Script
```js
console.log("Hello from Node.js!");
```

### ✅ CommonJS Modules
```js
// math.js
module.exports = {
  add: (a, b) => a + b
};

// app.js
const math = require('./math');
console.log(math.add(2, 3));
```

### ✅ Globals
```js
console.log(__dirname);    // Current folder
console.log(__filename);   // Full path to file
```

---

## 📁 3. File System (`fs`) & Path

### ✅ Reading Files
```js
const fs = require('fs');
const data = fs.readFileSync('file.txt', 'utf-8');
```

### ✅ Writing Files
```js
fs.writeFileSync('output.txt', 'Hello Zash!');
```

### ✅ Appending Files
```js
fs.appendFileSync('log.txt', 'New entry\n');
```

### ✅ Using `path.join` Safely
```js
const path = require('path');
const filePath = path.join(__dirname, 'data.txt');
```

---

## 🌐 4. HTTP Protocol Basics

| Method | Purpose           |
|--------|-------------------|
| GET    | Fetch data        |
| POST   | Create new data   |
| PUT    | Replace data      |
| PATCH  | Update partially  |
| DELETE | Remove data       |

### ✅ Request/Response Example
```http
POST /users
Content-Type: application/json

{
  "name": "Zash"
}
```

### ✅ Common Status Codes
- 200: OK
- 201: Created
- 400: Bad Request
- 404: Not Found
- 500: Server Error

---

## 📦 5. npm & Packages

### ✅ Initialize Project
```bash
npm init -y
```

### ✅ Install Packages
```bash
npm install chalk
```

### ✅ Dev Dependency
```bash
npm install --save-dev nodemon
```

### ✅ Use Installed Package
```js
const chalk = require('chalk');
console.log(chalk.green("Hello!"));
```

---

## 🔐 6. dotenv & .env

### ✅ Setup
```bash
npm install dotenv
```

### ✅ .env File
```
PORT=3000
```

### ✅ Load in App
```js
require('dotenv').config();
const port = process.env.PORT || 4000;
```

---

## ⚙️ 7. Tools

### ✅ nodemon
```bash
npm install -g nodemon
nodemon app.js
```

### ✅ Postman
- GUI tool to test APIs
- Supports all HTTP methods
- Can send headers, body, auth, etc.

### ✅ curl (optional)
```bash
curl -X POST -H "Content-Type: application/json" -d '{"name":"Zash"}' http://localhost:3000/users
```

---

## 📌 Summary

You're now ready to start building full Express.js APIs!  
Next stop: `const express = require('express')` 🚀
