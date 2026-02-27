# ☕ RESTful API — Spring Boot + JPA + PostgreSQL

I keep hearing "Spring Boot is enterprise-grade but hard to set up." I wanted to find out for myself.
Turns out the setup is fine — the interesting part is what happens *after* the basic CRUD works:
security, validation, documentation, containerization, testing. That's what this project is really about.

---

## Architecture

```
  Client (Postman / Frontend / cURL)
       │
       │  HTTPS  +  Authorization: Bearer <JWT>
       ▼
  ┌────────────────────────────────────────────┐
  │              Spring Boot App               │
  │                                            │
  │  ┌──────────────────────────────────────┐  │
  │  │         Spring Security Filter       │  │
  │  │   JwtAuthenticationFilter            │  │
  │  │   (validates token on every request) │  │
  │  └─────────────────┬────────────────────┘  │
  │                    │                        │
  │  ┌─────────────────▼────────────────────┐  │
  │  │         REST Controllers             │  │
  │  │  /api/users  /api/products  /api/auth│  │
  │  └─────────────────┬────────────────────┘  │
  │                    │                        │
  │  ┌─────────────────▼────────────────────┐  │
  │  │         Service Layer                │  │
  │  │  Business logic, DTO mapping         │  │
  │  └─────────────────┬────────────────────┘  │
  │                    │                        │
  │  ┌─────────────────▼────────────────────┐  │
  │  │    Spring Data JPA Repositories      │  │
  │  │  (auto-generated CRUD + custom       │  │
  │  │   queries via @Query / method names) │  │
  │  └─────────────────┬────────────────────┘  │
  └────────────────────┼────────────────────────┘
                       │
                       ▼
              PostgreSQL Database
         (+ pgAdmin for local inspection)
```

---

## What's implemented

- Full CRUD API with proper HTTP semantics (GET, POST, PUT, DELETE, PATCH)
- JWT auth: register → login → protected routes
- Bean Validation on all request bodies (`@Valid`, `@NotBlank`, `@Size`, etc.)
- Custom exception handling with `@ControllerAdvice` — no raw stack traces to the client
- Pagination and sorting on list endpoints (`?page=0&size=10&sort=name,asc`)
- Swagger UI auto-generated from annotations (`/swagger-ui/index.html`)
- Docker Compose: Spring app + PostgreSQL + pgAdmin (all three containers)
- JUnit + Mockito test suite with H2 in-memory DB for test isolation

---

## Running it

```bash
git clone https://github.com/elouafi-abderrahmane-2002/rest-api-spring-jpa.git
cd rest-api-spring-jpa

# Spin up everything with Docker Compose
docker-compose up --build

# Spring app  →  http://localhost:8081
# Swagger UI  →  http://localhost:8081/swagger-ui/index.html
# pgAdmin     →  http://localhost:5050
```

Or run locally without Docker:
```bash
# Requires PostgreSQL running on localhost:5432
mvn spring-boot:run
```

---

## Example API calls

```
# 1. Register
POST /api/auth/register
{
  "username": "abderrahmane",
  "email": "abderrahmane@example.com",
  "password": "securePass123"
}

# 2. Login → get JWT token
POST /api/auth/login
{ "email": "abderrahmane@example.com", "password": "securePass123" }
→ { "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..." }

# 3. Use token on protected endpoints
GET /api/products?page=0&size=5&sort=price,desc
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
→ { "content": [...], "totalPages": 4, "totalElements": 18 }
```

---

## Project layout

```
rest-api-spring-jpa/
│
├── src/main/java/
│   ├── controller/       ← REST endpoints
│   ├── service/          ← business logic
│   ├── repository/       ← Spring Data JPA interfaces
│   ├── model/            ← JPA entities (@Entity)
│   ├── dto/              ← Request/Response objects
│   ├── security/         ← JWT filter + config
│   └── exception/        ← @ControllerAdvice handlers
│
├── src/test/             ← JUnit + Mockito tests
├── docker-compose.yml
├── Dockerfile
└── pom.xml
```

---

## The thing that actually took time

Writing the JWT filter correctly. It's not hard conceptually — intercept every request, extract
the `Authorization` header, validate the token, set the `SecurityContext`. But Spring Security's
filter chain is opinionated and getting the order right (so your filter runs *before* the default
ones but *after* CORS) requires understanding how the chain actually works. Reading the source
code of `AbstractSecurityWebApplicationInitializer` was surprisingly useful.

The other thing: DTO mapping. Exposing JPA entities directly in API responses is a bad idea
(you leak DB structure, invite circular serialization issues with `@OneToMany`, etc.).
Setting up MapStruct to auto-generate mappers between entity ↔ DTO was worth every minute.

---

*Final-year engineering project — ENSET Mohammedia, Big Data & Cloud Computing*
*By **Abderrahmane Elouafi** · [LinkedIn](https://www.linkedin.com/in/abderrahmane-elouafi-43226736b/) · [Portfolio](https://my-first-porfolio-six.vercel.app/)*
