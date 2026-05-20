# Product Management REST API

This is a Spring Boot REST API for managing products with input validation and support for multiple databases.

## Features

- **GET /products** - Retrieve all products (200 OK)
- **GET /products/{id}** - Retrieve product by ID (200 if found, 404 if not found)
- **POST /products** - Create new product with validation (201 Created, 400 Bad Request if validation fails)

## Input Validation

When creating a product via POST:
- **name**: Required, cannot be empty or blank
- **price**: Required, must be greater than 0

If validation fails, the API returns a 400 Bad Request response with error details.

## Database Configuration

### Quick Start with H2 (In-Memory - No Setup Required)

H2 is ideal for testing and development as it requires no external database setup.

**Set the active profile in application.properties:**
```
spring.profiles.active=h2
```

Or pass it as a runtime argument:
```bash
java -jar -Dspring.profiles.active=h2 app.jar
```

H2 Console is available at: `http://localhost:8080/h2-console`
- JDBC URL: `jdbc:h2:mem:testdb`
- Username: `sa`
- Password: (leave empty)

### Production with MySQL

**Prerequisites:**
- MySQL server running on localhost:3306
- Database user: root / password: 123456
- Database will be auto-created if it doesn't exist

**Set the active profile:**
```
spring.profiles.active=mysql
```

Or pass it as a runtime argument:
```bash
java -jar -Dspring.profiles.active=mysql app.jar
```

## API Examples

### Get All Products
```bash
curl http://localhost:8080/products
```

### Get Product by ID
```bash
curl http://localhost:8080/products/1
```

### Create Product (Valid)
```bash
curl -X POST http://localhost:8080/products \
  -H "Content-Type: application/json" \
  -d '{"name": "Laptop", "price": 999.99}'
```

### Create Product (Invalid - Empty Name)
```bash
curl -X POST http://localhost:8080/products \
  -H "Content-Type: application/json" \
  -d '{"name": "", "price": 999.99}'
```
Response: 400 Bad Request with validation error message

### Create Product (Invalid - Negative Price)
```bash
curl -X POST http://localhost:8080/products \
  -H "Content-Type: application/json" \
  -d '{"name": "Laptop", "price": -50}'
```
Response: 400 Bad Request with validation error message

## Project Structure

```
src/
├── main/
│   ├── java/app/product/ra/
│   │   ├── Ex0304Application.java (Spring Boot Entry Point)
│   │   ├── controller/
│   │   │   └── ProductController.java (REST Endpoints)
│   │   ├── entity/
│   │   │   └── Product.java (JPA Entity with Validation)
│   │   ├── repository/
│   │   │   └── ProductRepository.java (Data Access Layer)
│   │   └── service/
│   │       └── ProductService.java (Business Logic)
│   └── resources/
│       ├── application.properties (Default MySQL config)
│       ├── application-h2.properties (H2 config)
│       └── application-mysql.properties (MySQL config)
```

## Technologies Used

- Spring Boot 4.0.6
- Spring Data JPA
- Spring Validation (Jakarta Bean Validation)
- Lombok
- MySQL Connector
- H2 Database (for testing)

