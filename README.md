# MEAN Stack Implementation on AWS

## Project Overview

This project involves the deployment of a **MEAN Stack** (MongoDB, Express, Angular, Node.js) web application on an AWS EC2 instance. The architecture consists of an Angular frontend communicating with a Node.js/Express backend, which performs CRUD operations on a MongoDB database stored locally on the server.

---

## Phase 1: Backend Configuration (Node.js)

### 1.1 Node.js Installation

Update the Ubuntu package manager and install Node.js using the Nodesource PPA to ensure compatibility with modern Express routes.

```bash
sudo apt update
sudo apt upgrade
sudo apt -y install curl dirmngr apt-transport-https lsb-release ca-certificates
curl -sL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs

```

> **Expected Output:** Running `node -v` should display the installed version (v18.x).

---

## Phase 2: Database Setup (MongoDB)

### 2.1 MongoDB Installation

Unlike the MERN project which used a managed Atlas cloud, this implementation installs **MongoDB 7.0** directly on the EC2 instance.

```bash
sudo apt-get install -y gnupg curl
curl -fsSL https://www.mongodb.org/static/pgp/server-7.0.asc | sudo gpg -o /usr/share/keyrings/mongodb-server-7.0.gpg --dearmor
echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-7.0.gpg ] https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/7.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-7.0.list
sudo apt-get install -y mongodb-org
sudo service mongodb start

```

> **Expected Output:** Running `sudo systemctl status mongodb` should show the service as "active (running)".

---

## Phase 3: Application Logic (Express & Mongoose)

### 3.1 Initializing the Project

Create the project directory, initialize the Node package manager, and install the necessary middleware.

```bash
sudo apt install -y npm
sudo npm install body-parser
mkdir Books && cd Books
npm init

```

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