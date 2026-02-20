# MEAN Stack Implementation on AWS

## Project Overview

This project involves deploying a **MEAN Stack** (MongoDB, Express, Angular, Node.js) web application on an AWS EC2 instance. The system manages a book register, allowing users to perform CRUD operations through an Angular frontend and a Node.js/Express backend.

---

## Phase 0: Provisioning the AWS EC2 Instance

Before installing software, you must provision the virtual hardware.

### 0.1 Launching the Instance

1. **AMI**: Choose **Ubuntu Server 24.04 LTS**.
2. **Instance Type**: Select `t2.micro` (Free Tier eligible).
3. **Key Pair**: Create or select a `.pem` file to allow SSH access.

### 0.2 Network Configuration (Security Groups)

Modify the **Inbound Rules** of your Security Group to allow traffic on the following ports:

| Protocol | Port Range | Source | Purpose |
| --- | --- | --- | --- |
| **SSH** | 22 | `0.0.0.0/0` | Remote Terminal Access |
| **Custom TCP** | 3300 | `0.0.0.0/0` | MEAN Web Application |

> **Expected Output**: The EC2 dashboard should show your instance as "Running".
> ![Instance provisioning](screenshoots/1.png)

---

## Phase 1: Environment & Database Setup

### 1.1 Install Node.js

Node.js executes the backend JavaScript code.

```bash
sudo apt update && sudo apt upgrade -y
sudo apt -y install curl dirmngr apt-transport-https lsb-release ca-certificates
curl -sL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs

```

> **Expected Output**: `node -v` displays v18.x or higher.
> ![Installation](screenshoots/2.png)

### 1.2 Install MongoDB 7.0

Install the database locally on the EC2 instance.

```bash
sudo apt-get install -y gnupg curl
curl -fsSL https://www.mongodb.org/static/pgp/server-7.0.asc | sudo gpg -o /usr/share/keyrings/mongodb-server-7.0.gpg --dearmor
echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-7.0.gpg ] https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/7.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-7.0.list
sudo apt-get update
sudo apt-get install -y mongodb-org
sudo systemctl start mongod

```

> **Expected Output**: `sudo systemctl status mongod` shows "active (running)".
> ![mongodb](screenshoots/3.png)

### 3.2 Defining the Schema (`models/book.js`)

Create a schema to model the book records in the database.

```javascript
const mongoose = require('mongoose');
const bookSchema = new mongoose.Schema({
  name: { type: String, required: true },
  isbn: { type: String, required: true, unique: true, index: true },
  author: { type: String, required: true },
  pages: { type: Number, required: true, min: 1 }
}, { timestamps: true });

module.exports = mongoose.model('Book', bookSchema);

```

### 3.3 Implementing the API Endpoints (`apps/routes.js`)

Define the CRUD routes for fetching, adding, and deleting book records.

```javascript
const Book = require('./models/book');

module.exports = function(app) {
  app.get('/book', async (req, res) => {
    try {
      const books = await Book.find();
      res.json(books);
    } catch (err) { res.status(500).json({ message: 'Error fetching books' }); }
  });

  app.post('/book', async (req, res) => {
    const book = new Book({
      name: req.body.name,
      isbn: req.body.isbn,
      author: req.body.author,
      pages: req.body.pages
    });
    const savedBook = await book.save();
    res.status(201).json({ message: 'Successfully added book', book: savedBook });
  });
};

```

---

## Phase 4: Frontend Development (AngularJS)

### 4.1 Accessing the Routes with AngularJS

Angular provides the dynamic view. Create a `public` folder and define the controller logic in `script.js` to perform actions on the book register.

```javascript
angular.module('myApp', [])
.controller('myCtrl', function($scope, $http) {
  function fetchBooks() {
    $http.get('/book').then(response => {
      $scope.books = response.data;
    });
  }
  fetchBooks();

  $scope.add_book = function() {
    const newBook = {
      name: $scope.Name,
      isbn: $scope.Isbn,
      author: $scope.Author,
      pages: $scope.Pages
    };
    $http.post('/book', newBook).then(() => fetchBooks());
  };
});

```

---

## Phase 5: Execution

### 5.1 Starting the Server (`server.js`)

Configure the main entry point to connect the database and start the web server on Port 3300.

```javascript
const express = require('express');
const app = express();
const mongoose = require('mongoose');
const PORT = process.env.PORT || 3300;

mongoose.connect('mongodb://localhost:27017/test', {
  useNewUrlParser: true, useUnifiedTopology: true
}).then(() => console.log('MongoDB connected'));

app.use(express.static(__dirname + '/public'));
app.use(require('body-parser').json());
require('./apps/routes')(app);

app.listen(PORT, () => console.log(`Server up: http://localhost:${PORT}`));

```

> **Final Verification:** Access the application at `http://<Public-IP>:3300`.

---