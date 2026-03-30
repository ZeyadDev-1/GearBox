# GearBox 🛒✨

GearBox is a Spring Boot e-commerce demo application with a customer storefront, shopping cart, checkout flow, and a simple admin dashboard for product management.

## Tech Stack
- Java 21
- Spring Boot 3.3.1
- Spring Web + Thymeleaf
- Spring Data JPA + Validation
- H2 in-memory database
- Bootstrap 5.3 (CDN)

## Features
- Browse products and open product details
- Search and filter products by category
- Cart management (add, update quantity, remove, clear cart)
- Checkout flow with stock validation and inventory updates
- Admin login and dashboard for add/edit/delete product operations
- Image upload for products
- Internationalization (English and Turkish)

## Prerequisites
- JDK 21+
- Maven 3.8+ (or use the included Maven Wrapper)

## Run Locally
```bash
./mvnw spring-boot:run
```

App URLs:
- Storefront: `http://localhost:8080/`
- Admin login: `http://localhost:8080/admin/login`
- H2 console: `http://localhost:8080/h2-console`

H2 connection settings:
- JDBC URL: `jdbc:h2:mem:testdb`
- Username: `sa`
- Password: *(empty)*

## Test
```bash
./mvnw test
```

## Admin Credentials (current implementation)
- Username: `admin`
- Password: `admin123`

> Note: Admin credentials are currently hardcoded in `ProductController` and should be replaced with a secure authentication mechanism for production use.
