
# Product API

This project was created as an experiment for Gemini CLI.

This is a simple REST API for managing products, written in Go.

## How to Run

1. **Clone the repository:**
   ```bash
   git clone https://github.com/atsushi-kitazawa/product-api.git
   cd product-api
   ```

2. **Run the server:**
   ```bash
   go run .
   ```
   The server will start on port 8080.

## API Endpoints

* **GET /products**: Get all products
* **GET /products/{id}**: Get a single product by ID
* **POST /products**: Create a new product
* **PUT /products/{id}**: Update a product by ID
* **DELETE /products/{id}**: Delete a product by ID

### Example using curl

**Create a product:**
```bash
curl -X POST -H "Content-Type: application/json" -d '{"name":"Test Product", "price":100}' http://localhost:8080/products
```

**Get all products:**
```bash
curl http://localhost:8080/products
```
