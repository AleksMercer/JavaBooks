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
```

<img width="1573" height="635" alt="JavaBooks (1)" src="https://github.com/user-attachments/assets/1fcd9c62-32a0-4d80-bd62-b81836a58474" />
<img width="1573" height="635" alt="JavaBooks (3)" src="https://github.com/user-attachments/assets/e39ab11b-0b46-4b44-ab84-cc175f0a5c40" />
<img width="1573" height="635" alt="JavaBooks (2)" src="https://github.com/user-attachments/assets/d6b6200b-3dc1-4896-b002-11f534406097" />
<img width="1151" height="350" alt="JavaBooks (5)" src="https://github.com/user-attachments/assets/250ca5ea-b758-4b97-8e9e-43c774240014" />
<img width="782" height="366" alt="JavaBooks (4)" src="https://github.com/user-attachments/assets/bfa76184-47c6-4d09-a684-b719906f78e4" />
