[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/1CwpCBhw)
## Your Info:
1. Matric Number:294692
1. Name: Muhammad Danial Bin Mohd Faris

## Objective:
Learn how to build a simple Spring Boot backend application that performs CRUD operations for managing `User` data using a RESTful API. This is part of Assignment-1 training.

## Instruction:

1. Refer to Assignment-1.
2. You need to develop CRUD operations for managing `User` data using Spring Boot.

## Submission

1. Add your matric number and name.
2. Upload all the source codes in this repo.
3. Screenshot the output from the browser. Display in README.md.
4. List the endpoints.
5. SQL command.

## SQL Command for creating User table

CREATE TABLE users (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL
);

## SQL Command for inserting User data

INSERT INTO users (name, email) VALUES
('John Doe', 'john.doe@example.com'),
('Jane Smith', 'jane.smith@example.com');

## List the endpoints

| Method | Endpoint         | Description            |
|--------|------------------|------------------------|
| GET    | `/api/users`     | Retrieve all users     |
| GET    | `/api/users/{id}`| Retrieve a user by ID  |
| POST   | `/api/users`     | Create a new user      |
| PUT    | `/api/users/{id}`| Update an existing user|
| DELETE | `/api/users/{id}`| Delete a user by ID    |
## Output from the browser

