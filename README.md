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
![Screenshot (298)](https://github.com/user-attachments/assets/75631bfc-101f-4a9f-a3b0-72776c512736)
![Screenshot (299)](https://github.com/user-attachments/assets/d27928d5-47a8-408d-9d3e-f2aa4d9c6e26)
![Screenshot 2025-04-23 000727](https://github.com/user-attachments/assets/0be1370e-70f7-41f1-8037-20fe5949d1f9)
![Screenshot 2025-04-23 000949](https://github.com/user-attachments/assets/5be193f2-97bb-4f43-a639-36ecfa0c4ac6)
![Screenshot 2025-04-23 000517](https://github.com/user-attachments/assets/16a5c6e0-0cd1-44a8-9589-c4fd88930b2d)
![Screenshot (300)](https://github.com/user-attachments/assets/eb6c6217-e102-4aca-bb9e-824db5bf4a33)
![Screenshot (301)](https://github.com/user-attachments/assets/3eca1514-747b-41a8-b27e-bcad6faa77f2)
![Screenshot 2025-04-23 001226](https://github.com/user-attachments/assets/a8cb57ee-21a1-4271-b412-7b4ede938c05)

