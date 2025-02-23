### **REST Project Wiki**

Welcome to the **REST Project Wiki**! This documentation provides a complete roadmap for the **RESTful API built with Spring Boot**, including the current status, detailed features, and development guidelines. The project is designed with a focus on **security**, **scalability**, **maintainability**, and **high-quality code**.

---

## **Table of Contents**
1. [Project Overview](#project-overview)  
2. [Features](#features)  
3. [Technologies Used](#technologies-used)  
4. [How to Set Up](#how-to-set-up)  
5. [Endpoints Overview](#endpoints-overview)  
6. [Detailed Implementation](#detailed-implementation)  
7. [Roadmap](#roadmap)  
8. [Contributing](#contributing)

---

## **Project Overview**
The **REST Project** is a flexible, and well-documented **REST API** for managing cloud vendors, services, clients, and their usage contracts. It features:
- **Authentication and Authorization:** With Spring Security and JWT for secure access.
- **Full CRUD Operations:** For cloud vendors, services, clients, and usage contracts.
- **Advanced Queries:** Including pagination, sorting, filtering, and statistics.
- **High Scalability:** Ready to handle large datasets with pagination, caching, and rate limiting.
- **Production-Ready Logging:** Configured logs in JSON format for structured monitoring.
- **Extensibility:** Easily extendable with modular service and repository layers.

---

## **Features**

### **1. Authentication and Authorization**
- Secure user login with JWT authentication.  
- Role-based access control (`USER`, `ADMIN`) using Spring Security.

### **2. CRUD Functionalities**
- **Cloud Vendors:** Manage providers of cloud services.  
- **Cloud Services:** Manage services offered by vendors.  
- **Clients:** Manage clients who consume cloud services.  
- **Usage Contracts:** Create and manage contracts between clients and services.

### **3. Advanced Queries**
- List services contracted by a client.  
- List clients who contracted a specific service.  
- Filter contracts by status or date range.  
- Generate statistics on contracts grouped by status.

### **4. Pagination and Sorting**
- Paginate through large datasets with Spring Data Pageable.  
- Order results dynamically (e.g., by name or date).

### **5. Detailed Error Handling**
- Structured error responses:
    ```json
    {
      "timestamp": "2025-02-22T10:18:00",
      "status": 404,
      "error": "Not Found",
      "message": "Client not found with ID: 5",
      "path": "/clients/5"
    }
    ```

### **6. Enhanced Logging**
- Automatic logging for method entry, exit, and exceptions in services using Spring AOP.  
- JSON-based structured logs for production readiness using Logback and Logstash.

### **7. Rate Limiting**
- Protect critical endpoints from abuse by limiting the number of requests per IP (100 requests per minute).  
- Returns **429 Too Many Requests** when the limit is exceeded.

### **8. Documentation**
- Fully interactive API documentation via Swagger/OpenAPI:
    - URL: `http://localhost:8080/swagger-ui/index.html`

---

## **Technologies Used**

- **Spring Boot 3.0**: Framework for application development.  
- **Spring Security**: For authentication and authorization.  
- **JWT (JSON Web Tokens)**: For token-based authentication.  
- **Spring Data JPA**: Simplifies interaction with databases.  
- **PostgreSQL**: Relational database for reliable data storage.  
- **Swagger/OpenAPI**: For interactive API documentation.  
- **ModelMapper**: For mapping entities to DTOs seamlessly.  
- **Lombok**: For reducing boilerplate code.  
- **BCrypt**: For secure password encryption.  
- **Logstash Encoder**: For JSON-based logs suitable for ELK (Elastic Stack).

---

## **How to Set Up**

### **Requirements**
1. **Java 21** installed and configured.  
2. **PostgreSQL** running locally or remotely.  
3. **Environment Variables** configured:
    - `DATABASE_URL`: URL for PostgreSQL database.
    - `DATABASE_USERNAME`: Database username.
    - `DATABASE_PASSWORD`: Database password.

### **Steps**
1. Clone the repository:
   ```bash
   git clone https://github.com/joe-higashii/rest-project.git
   ```
2. Navigate to the project directory:
   ```bash
   cd rest-project
   ```
3. Build and run the project:
   ```bash
   mvn clean install
   mvn spring-boot:run
   ```
4. Access the API documentation:
   ```
   http://localhost:8080/swagger-ui/index.html
   ```

---

## **Endpoints Overview**

### **Authentication**
- `POST /auth/register` - Register a new user.  
- `POST /auth/login` - Authenticate and generate a token.  
- `POST /auth/renew-token` - Renew a token before it expires.

### **Cloud Vendors**
- `POST /cloudvendor` - Create a vendor.  
- `GET /cloudvendor/{vendorId}` - Retrieve vendor details.  
- `PUT /cloudvendor/{vendorId}` - Update vendor information.  
- `DELETE /cloudvendor/{vendorId}` - Delete a vendor.

### **Clients**
- `POST /clients` - Create a client.  
- `GET /clients` - Retrieve all clients (with pagination).  
- `GET /clients/{id}` - Retrieve details of a specific client.

### **Usage Contracts**
- `POST /usage-contracts` - Create a usage contract.  
- `GET /usage-contracts` - Retrieve all contracts (with pagination).  
- `PUT /usage-contracts/{id}` - Update a contract.  
- `DELETE /usage-contracts/{id}` - Delete a contract.

---

## **Detailed Implementation**

### **1. DTO Usage**
- **Input DTOs:** Ensure safe data input (e.g., `CreateClientRequest`, `UpdateCloudVendorRequest`).  
- **Output DTOs:** Provide secure and concise responses (e.g., `ClientDTO`, `UsageContractDTO`).  
- **BaseDTO:** Reduces duplication by centralizing common fields (e.g., `id`).

### **2. Error Handling**
Centralized in a `GlobalExceptionHandler`:
- Custom exceptions like `ResourceNotFoundException`, `BadRequestException`.  
- Structured error responses with additional context (`timestamp`, `path`, etc.).

### **3. Logging**
Logging has been abstracted using **Spring AOP**:
- Logs are automatically generated for method entry, exit, and exceptions in services.

### **4. Pagination and Sorting**
Endpoints support `page`, `size`, and `sort` parameters for pagination:
```http
GET /clients?page=0&size=5&sort=name,asc
```

---

## **Roadmap**

1. **Caching**:
   - Use Spring Cache to improve performance in frequently accessed endpoints.  
2. **Expand Tests**:
   - Add unit and integration tests using JUnit and Mockito.  
3. **Monitoring**:
   - Integrate Spring Boot Actuator for tracking health and metrics.  
4. **Performance Optimization**:
   - Optimize database queries with indexes for frequently accessed data.

---

## **Contributing**

Contributions are welcome! To contribute:
1. Fork the repository.  
2. Create a feature branch:
   ```bash
   git checkout -b feature/new-feature
   ```
3. Make your changes and run tests.  
4. Push the branch and open a Pull Request.

---

## **Contact**
- **Author:** Joedson Mendes de Amorim  
- **Email:** [[joedsondeamorim@outlook.com](mailto:joedsondeamorim@outlook.com)](mailto:joedsondeamorim@outlook.com)
