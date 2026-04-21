# SwiftWallet (In Progress)

This is an interview-prep backend project built with Spring Boot.
I am currently implementing core user and authentication features step by step.

## Current Features

- User signup and login
- JWT-based stateless authentication
- Password hashing with BCrypt
- Role field support (`ROLE_USER`)
- Protected APIs with Spring Security filter chain

## Tech Stack

- Java 17
- Spring Boot 3
- Spring Security
- Spring Data JPA
- H2 Database
- Gradle

## Run Locally

```bash
cd user-service
./gradlew bootRun
```

## API Endpoints (Current)

- `POST /auth/signup`
- `POST /auth/login`
- User APIs under `/api/users/**` (secured based on current config)

## Status

Project is actively in progress. Next steps include better role-based authorization, validation, and tests.