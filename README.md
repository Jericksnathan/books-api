# Books API

A simple REST API to manage a list of books using Node.js and Express. This project stores books in memory and supports CRUD operations.

---

## Project Setup

1. Install dependencies:

```bash
npm install
2.Start the server:

node server.js


Server runs on: http://localhost:3000

API Endpoints
1. Root

GET / → Returns a welcome message
Example: 📚 Welcome to the Books API

2. Get All Books

GET /api/books → Returns all books in JSON

3. Get a Single Book

GET /api/books/:id → Returns a book by ID

4. Add a New Book

POST /api/books → Add a book (JSON body)

{
  "title": "Book Title",
  "author": "Author Name"
}

5. Update a Book

PUT /api/books/:id → Update a book by ID (JSON body)

6. Delete a Book

DELETE /api/books/:id → Deletes a book by ID

Tools Used

Node.js

Express.js

Postman (for testing)

just make sure you dont open the server for seeing the books added in server with chrome while using postman it gives some error while CRUD operations 

This is simple, clean, and ready to submit.  

