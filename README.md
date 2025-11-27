This project provides a simple CRUD API built using Azure Functions (Python). Product data is stored in a Cosmos DB container. The API supports creating, reading, updating, and deleting product documents.

Features

POST, GET, PUT, DELETE endpoints

Stores product data in Cosmos DB

Partition key: /id

Basic validation for id and price

Returns appropriate status codes such as 201, 200, 404, 204, 400
