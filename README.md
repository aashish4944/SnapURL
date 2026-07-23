# SnapURL – URL Shortener Service

## Overview

SnapURL is a backend URL shortening service developed using **Java**, **Spring Boot**, and **MySQL**. It allows users to generate compact short URLs from long URLs and redirects users to the original destination using the generated short link.

The project follows the **Controller–Service–Repository** layered architecture and exposes RESTful APIs for managing URL records.

---

## Features

* Generate short URLs from long URLs
* Base62 encoding for compact and unique short links
* Redirect short URLs to the original destination
* RESTful CRUD APIs for URL management
* Persistent storage using MySQL and JPA/Hibernate
* Layered architecture (Controller, Service, Repository)
* API testing with Postman

---

## Tech Stack

* Java
* Spring Boot
* Spring MVC
* Spring Data JPA (Hibernate)
* MySQL
* Maven
* REST APIs
* Postman

---

## Project Structure

```
src
├── controller
├── service
├── repository
├── entity
├── dto
├── exception
├── config
└── resources
```

---

## API Endpoints

| Method | Endpoint         | Description                  |
| ------ | ---------------- | ---------------------------- |
| POST   | `/api/urls`      | Create a short URL           |
| GET    | `/api/urls/{id}` | Retrieve URL details         |
| PUT    | `/api/urls/{id}` | Update an existing URL       |
| DELETE | `/api/urls/{id}` | Delete a URL                 |
| GET    | `/{shortCode}`   | Redirect to the original URL |

---

## How It Works

1. The user submits a long URL.
2. The application generates a unique Base62 short code.
3. The mapping between the short code and original URL is stored in MySQL.
4. When the short URL is accessed, the application retrieves the original URL and redirects the user.

---

## Installation

### Clone the repository

```bash
git clone https://github.com/your-username/SnapURL.git
```

### Navigate to the project

```bash
cd SnapURL
```

### Configure the database

Update the MySQL configuration in `application.properties`.

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/snapurl
spring.datasource.username=YOUR_USERNAME
spring.datasource.password=YOUR_PASSWORD
```

### Run the application

```bash
mvn spring-boot:run
```

---

## Testing

The REST APIs were tested using **Postman** to verify URL creation, retrieval, update, deletion, and redirection.

---

## Future Improvements

* User authentication and authorization
* URL expiration support
* Click analytics
* Custom short URLs
* QR code generation
* Rate limiting
* Docker deployment

---

## Learning Outcomes

Through this project, I strengthened my understanding of:

* REST API development
* Spring Boot application architecture
* Spring Data JPA and Hibernate
* MySQL integration
* Layered backend architecture
* HTTP methods and status codes
* API testing using Postman

---

## Author

**Aashish Sharma**

If you found this project helpful, feel free to star the repository.
