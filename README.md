# 📚 Online Book Store (Java Console Project)

This is a simple **Online Book Store System** built using **Core Java 8**.  
It demonstrates key Java programming concepts such as **Classes and Objects**, **Collections Framework**, **Streams**, and **Optional**.  
The application allows users to view, search, filter, and group books efficiently.

---

## 🚀 Features

✅ Store a list of books with details:
- Title  
- Author  
- Price  
- Publish Date  

✅ Filter books by price  
✅ Group books by publication year  
✅ Search for a book by title (using `Optional`)  
✅ Display all available books  
✅ Sort books by price  

---

## 🧠 Concepts Used

- Object-Oriented Programming (OOP)
- Collections Framework (`List`, `Map`)
- Java 8 Streams API
- Lambda Expressions
- Optional Class
- Grouping and Filtering with Collectors

---

## 🗂️ Project Structure

src/
└── com/bookstore/
├── Book.java
├── BookStore.java
└── BookStoreApp.java


---

## 🧩 Code Overview

### 1️⃣ Book.java
Represents a single **Book** entity with fields like title, author, price, and publish date.  
Includes validation and an overridden `toString()` for readable output.

### 2️⃣ BookStore.java
Handles all operations such as:
- Adding and removing books  
- Filtering books by price  
- Grouping by publication year  
- Searching by title using `Optional`  
- Sorting books by price  
- Displaying all books

### 3️⃣ BookStoreApp.java
Main class to run the application and demonstrate all features step by step.

---

## 💻 Example Output

=== All Books in Store ===
Book { Title: Head First Java, Author: Kathy Sierra & Bert Bates, Price: 700.00, publishDate: 2017-12-03 }
Book { Title: Effective Java, Author: Joshua Bloch, Price: 4003.00, publishDate: 2018-01-03 }
...

=== Books priced at or under $40 ===
(No books under 40 in current dataset)

=== Books grouped by publish year ===
2017:
Book { Title: Head First Java, ... }
2018:
Book { Title: Effective Java, ... }

=== Search for 'Advanced Java' ===
Book not found.

=== Books sorted by price (low to high) ===
Book { Title: The C Programming Language, ... }
Book { Title: Clean Code: A Handbook of Agile Software Craftsmanship, ... }
...


---

## 🧱 Technologies Used

- **Language:** Java 8  
- **IDE:** IntelliJ IDEA / Eclipse  
- **Paradigm:** Object-Oriented Programming  
- **Concepts:** Streams, Optional, Lambda Expressions  

---
