# Books REST API

A simple Spring Boot REST API for managing books with full CRUD operations.

## 🚀 Technologies Used
- Java 17
- Spring Boot 3.5.7
- Spring Web
- Spring Data JPA
- H2 Database
- Maven

## 📋 API Endpoints

| Method | Endpoint | Description | Status |
|--------|----------|-------------|---------|
| GET | `/api/books` | Get all books | 200 |
| GET | `/api/books/{id}` | Get book by ID | 200 |
| POST | `/api/books` | Create new book | 201 |
| PUT | `/api/books/{id}` | Update book | 200 |
| DELETE | `/api/books/{id}` | Delete book | 204 |

## 📊 Data Model
```json
{
  "id": 1,
  "title": "Book Title",
  "author": "Book Author"
}