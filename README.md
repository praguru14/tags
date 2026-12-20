# Tags — Angular and Spring Boot

A full-stack learning application with a TypeScript frontend and Java backend.

## Architecture

- `app-front/` — Angular 17.2 frontend
- `backend/` — Java 17, Spring Boot 3.2.3 backend
- `mysql/` — database-related project files

The backend dependencies include Spring MVC, JPA, MySQL, Spring Security, JWT, validation and OpenAPI.

## Local development

Install Java 17, Maven and Node.js/npm. Provision a local MySQL database and review the backend configuration. Supply secrets through local environment-specific settings rather than committing them.

Backend:

    cd backend
    ./mvnw spring-boot:run

Frontend, in a separate terminal:

    cd app-front
    npm ci
    npm start

Review the frontend API base URL and backend server port for your environment.

## Build and test

- Backend: `./mvnw test` from `backend/`.
- Frontend: `npm run build` and `npm test` from `app-front/`.

## Existing deployments

- [Frontend](https://tags-taupe.vercel.app/)
- [Backend](https://tags-priv.onrender.com)

Deployment availability and local runtime have not been revalidated.
