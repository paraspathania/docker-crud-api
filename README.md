# Docker CRUD API

A simple REST API built with Node.js, Express, and MongoDB, fully containerized using Docker Compose.

## Project Description
This project provides a robust backend service featuring a complete set of CRUD (Create, Read, Update, Delete) operations for managing "Items". The architecture separates the application into a web server (Node.js/Express API) and a database service (MongoDB). Both services run in separate Docker containers, and the entire application lifecycle is orchestrated by Docker Compose via a top-level `compose.yaml` file.

## Technologies Used
- Node.js & Express
- Mongoose & MongoDB
- Docker & Docker Compose

## How to Run the Application

### Prerequisites
- Docker installed on your machine
- Docker Compose installed on your machine

### Instructions
1. Clone this repository to your local machine.
2. Navigate to the root directory containing `compose.yaml`.
3. Build and start the containers in detached mode:
   ```bash
   docker compose up -d --build
   ```
4. The API will now be accessible at `http://localhost:3000`.
5. To stop the application:
   ```bash
   docker compose down
   ```

## Resources

- **Postman API Collection:** [Docker CRUD API Collection](https://paraspathania705-6021169.postman.co/workspace/Delta's-Team's-Workspace~215dc491-2860-4660-8831-347c8da683f1/collection/50071807-f5cd08ba-aae6-4957-82a3-2d4916c7e7b1?action=share&creator=50071807)
- **Docker Hub Image URL:** [paraspathania016/docker-crud-api](https://hub.docker.com/repository/docker/paraspathania016/docker-crud-api/general)

## API Endpoints

- `POST /items` - Create a new item
- `GET /items` - Retrieve all items
- `GET /items/:id` - Retrieve a specific item by ID
- `PUT /items/:id` - Update an item
- `DELETE /items/:id` - Delete an item

### Example JSON Payload for Item
```json
{
  "name": "Sample Item",
  "description": "This is a sample description.",
  "price": 29.99
}
```
