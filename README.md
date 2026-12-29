# BlogApp

REST API for a blogging platform built with Spring Boot, Spring Security, JWT authentication, and PostgreSQL.

## Features

- User registration and stateless JWT authentication (`/register`, `/login`)
- Role-based access control with Spring Security
- CRUD operations for articles and users
- Published article filtering, title listing, and search by title
- Article comments

## Tech Stack

- Java, Spring Boot 3.4, Spring Security, JWT (`jjwt`)
- Spring Data JPA / Hibernate, PostgreSQL
- ModelMapper, Lombok, Maven

## API Endpoints

### Authentication
| Method | Path | Description |
| :--- | :--- | :--- |
| `POST` | `/register` | Register a new user and issue JWT |
| `POST` | `/login` | Authenticate user and issue JWT |

### Users
| Method | Path | Description |
| :--- | :--- | :--- |
| `GET` | `/users` | Get all users |
| `GET` | `/users/{id}` | Get user by ID |
| `POST` | `/users` | Create user |
| `PUT` | `/users/{id}` | Update user data |

### Articles
| Method | Path | Description |
| :--- | :--- | :--- |
| `GET` | `/articles/published` | Get all published articles |
| `GET` | `/articles/all` | Get titles of published articles |
| `GET` | `/articles/{id}` | Get article by ID |
| `GET` | `/articles/search?title=...` | Search articles by title |
| `POST` | `/articles/create` | Create a new article |
| `PUT` | `/articles/{id}` | Update article |
| `DELETE` | `/articles/{id}` | Delete article |

### Comments
| Method | Path | Description |
| :--- | :--- | :--- |
| `GET` | `/articles/{id}/comments` | Get comments for an article |
| `POST` | `/articles/{id}/comments` | Add a comment to an article |

## Running Locally

1. Create a PostgreSQL database named `blogDB` and configure connection credentials in `src/main/resources/application.properties`.
2. Build and run the application:

```bash
mvn spring-boot:run
```
