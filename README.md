# NodeJS & REST API Experiments

## Index

1. [Experiment 1: Install Node.js and Print "Hello World"](#experiment-1-install-nodejs-and-print-hello-world)
2. [Experiment 2: Basic Node.js HTTP Server](#experiment-2-basic-nodejs-http-server)
3. [Experiment 3: Test GET and POST with Postman](#experiment-3-test-get-and-post-with-postman)
4. [Experiment 4: ExpressJS App with CRUD Routes](#experiment-4-expressjs-app-with-crud-routes)
5. [Experiment 5: Express Middleware for Logging & JSON Parsing](#experiment-5-express-middleware-for-logging--json-parsing)
6. [Experiment 6: Connect Node.js to MongoDB with Mongoose](#experiment-6-connect-nodejs-to-mongodb-with-mongoose)
7. [Experiment 7: Mongoose Schema & Insert Records](#experiment-7-mongoose-schema--insert-records)
8. [Experiment 8: Full CRUD REST API with Express & Mongoose](#experiment-8-full-crud-rest-api-with-express--mongoose)
9. [Experiment 9: Status Codes & Error Handling](#experiment-9-status-codes--error-handling)
10. [Experiment 10: Mongoose Schema Validation](#experiment-10-mongoose-schema-validation)

---

## Experiment 1: Install Node.js and Print "Hello World"

**Objective:** Install Node.js and npm, and create a simple script to print "Hello World".

**Implementation:**
- Download and install Node.js from [nodejs.org](https://nodejs.org/).
- Create a file `exp1.js` with the following code:
  ```js
  console.log("Hello World");
  ```
- Run the script using:
  ```sh
  node exp1.js
  ```

**Output:**
```
Hello World
```

---

## Experiment 2: Basic Node.js HTTP Server

**Objective:** Create a basic HTTP server that returns "Hello REST API".

**Implementation:**
- Create `exp2.js`:
  ```js
  const http = require('http');
  const server = http.createServer((req, res) => {
    res.writeHead(200, { 'Content-Type': 'text/plain' });
    res.end('Hello REST API');
  });
  server.listen(3000, () => console.log('Server running on port 3000'));
  ```
- Run the server:
  ```sh
  node exp2.js
  ```
- Open `http://localhost:3000` in your browser.

**Output:**
- Browser displays: `Hello REST API`

---

## Experiment 3: Test GET and POST with Postman

**Objective:** Test GET and POST requests and analyze HTTP status codes.

**Implementation:**
- Use the server from Experiment 2 or create endpoints for GET and POST in `exp3.js`.
- Use [Postman](https://www.postman.com/) to send requests:
  - GET: `http://localhost:3000/`
  - POST: `http://localhost:3000/` with a JSON body
- Observe status codes (200, 201, 404, etc.) in Postman.

**Output:**
- Screenshot: Postman showing GET/POST requests and responses.

---

## Experiment 4: ExpressJS App with CRUD Routes

**Objective:** Setup ExpressJS and create routes for GET, POST, PUT, DELETE.

**Implementation:**
- Install Express:
  ```sh
  npm install express
  ```
- Create `exp4.js`:
  ```js
  const express = require('express');
  const app = express();
  app.use(express.json());
  app.get('/resource', (req, res) => res.send('GET resource'));
  app.post('/resource', (req, res) => res.send('POST resource'));
  app.put('/resource', (req, res) => res.send('PUT resource'));
  app.delete('/resource', (req, res) => res.send('DELETE resource'));
  app.listen(3000, () => console.log('Express app running on port 3000'));
  ```
- Test routes with Postman.

**Output:**
- Screenshot: Postman showing CRUD requests.

---

## Experiment 5: Express Middleware for Logging & JSON Parsing

**Objective:** Implement middleware for logging and JSON body parsing.

**Implementation:**
- Use `morgan` for logging:
  ```sh
  npm install morgan
  ```
- Update `exp5.js`:
  ```js
  const express = require('express');
  const morgan = require('morgan');
  const app = express();
  app.use(morgan('dev'));
  app.use(express.json());
  // ...routes...
  app.listen(3000);
  ```

**Output:**
- Screenshot: Terminal showing logs for each request.

---

## Experiment 6: Connect Node.js to MongoDB with Mongoose

**Objective:** Connect Node.js to MongoDB using Mongoose.

**Implementation:**
- Install Mongoose:
  ```sh
  npm install mongoose
  ```
- Create `exp6.js`:
  ```js
  const mongoose = require('mongoose');
  mongoose.connect('mongodb://localhost:27017/expdb', { useNewUrlParser: true, useUnifiedTopology: true })
    .then(() => console.log('Connected to MongoDB'))
    .catch(err => console.error('Connection error', err));
  ```

**Output:**
- Terminal: `Connected to MongoDB`

---

## Experiment 7: Mongoose Schema & Insert Records

**Objective:** Create a Mongoose schema for a resource (e.g., Student) and insert records.

**Implementation:**
- Update `exp7.js`:
  ```js
  const mongoose = require('mongoose');
  mongoose.connect('mongodb://localhost:27017/expdb');
  const studentSchema = new mongoose.Schema({ name: String, email: String });
  const Student = mongoose.model('Student', studentSchema);
  const student = new Student({ name: 'Alice', email: 'alice@example.com' });
  student.save().then(() => console.log('Student saved'));
  ```

**Output:**
- Terminal: `Student saved`

---

## Experiment 8: Full CRUD REST API with Express & Mongoose

**Objective:** Develop a full CRUD REST API for a resource using Express and Mongoose.

**Implementation:**
- Update `exp8.js` to include CRUD endpoints for Student resource.
- Use Express routes and Mongoose methods (`find`, `save`, `findByIdAndUpdate`, `findByIdAndDelete`).

**Output:**
- Screenshot: Postman showing CRUD operations.

---

## Experiment 9: Status Codes & Error Handling

**Objective:** Implement status codes and error handling for invalid requests.

**Implementation:**
- In `exp9.js`, use Express error handling middleware and set appropriate status codes (e.g., 400, 404, 500).

**Output:**
- Screenshot: Postman showing error responses.

---

## Experiment 10: Mongoose Schema Validation

**Objective:** Add Mongoose schema validation (required fields, email format).

**Implementation:**
- In `exp10.js`, update the schema:
  ```js
  const studentSchema = new mongoose.Schema({
    name: { type: String, required: true },
    email: { type: String, required: true, match: /.+\@.+\..+/ }
  });
  ```
- Test with invalid data to see validation errors.

**Output:**
- Screenshot: Postman showing validation error response.

---

> **Note:**
> REST API - NODE JS , EXPRESS JS , MongoDB
