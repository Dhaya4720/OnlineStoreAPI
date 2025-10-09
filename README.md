# Product Management API Testing

## 1. Overview
This repository provides a comprehensive Postman collection for testing RESTful **Product Management APIs**, ensuring CRUD functionality, data consistency, and schema validation for all endpoints under `{{baseurl}}/products`.  
It validates functionalities such as retrieving all products, limiting and sorting data, managing categories, and performing product creation, update, and deletion.

**Key Objectives:**
- Automate regression testing of all product endpoints.  
- Validate response structure and business logic (limit, sort, category filters).  
- Enable smooth integration with CI/CD pipelines.

---

## 2. Technologies and Tools Used
- Postman  
- Postman CLI  
- Newman CLI  
- Jenkins CI  
- JSON Schema Validation  
- REST APIs (FakeStore API)

---

## 3. Project Structure

| Request Name | HTTP Method | Description |
|---------------|-------------|--------------|
| Get All Products | GET | Fetches all products and validates schema & data integrity. |
| Get Limited Products | GET | Retrieves a limited number of products using `limit` query param. |
| Get Sorted Products | GET | Returns products sorted in ascending or descending order. |
| Get Product by ID | GET | Fetches a single product by its unique ID. |
| Get Products (Limit + Sort) | GET | Retrieves products with combined limit and sort filters. |
| Get All Categories | GET | Fetches all product categories and validates array schema. |
| Add Product | POST | Creates a new product and validates the returned object. |
| Update Product | PUT | Updates an existing product and checks for consistency. |
| Partial Update Product | PATCH | Updates specific product fields and validates schema. |
| Delete Product | DELETE | Deletes an existing product and confirms its removal. |

**Total Requests:** 10  
**Methods Covered:** `GET`, `POST`, `PUT`, `PATCH`, `DELETE`  
**Test Coverage:** Validation, sorting logic, schema compliance, and CRUD consistency.  
**Pre-request Scripts:** Used for setting up dynamic variables like `limit`, `sort`, and product data.  

---

## 4. Environment and Variables

| Variable | Description |
|-----------|--------------|
| `baseurl` | Base URL for the product API (e.g., `https://fakestoreapi.com/`). |
| `id` | Dynamic variable for referencing product IDs. |
| `title`, `price`, `description`, `category`, `image` | Used in POST, PUT, and PATCH requests. |
| `limit` | Sets the number of products returned by limited queries. |
| `sort` | Defines the sorting order (`asc` or `desc`). |

---

## 5. Request Details and Validation Logic

### 5.1 Get All Products
- **Endpoint:** `{{baseurl}}/products`
- **Tests:**
  - Status code `200`.
  - Response is an array and not empty.
  - Schema validation for each product: `id`, `title`, `price`, `description`, `category`, `image`, `rating`.

### 5.2 Get Limited Products
- **Endpoint:** `{{baseurl}}/products?limit={{limit}}`
- **Tests:**
  - Validate array length equals `{{limit}}`.
  - Response not empty and schema matches expected structure.

### 5.3 Get Sorted Products
- **Endpoint:** `{{baseurl}}/products?sort={{sort}}`
- **Tests:**
  - Validate sorting order by checking first product’s `id`.
  - Confirm schema validity across items.

### 5.4 Get Product by ID
- **Endpoint:** `{{baseurl}}/products/{{id}}`
- **Tests:**
  - Status code `200`.
  - Response is an object and contains correct `id`.
  - JSON Schema validation.

### 5.5 Get Products (Limit + Sort)
- **Endpoint:** `{{baseurl}}/products?limit={{limit}}&sort={{sort}}`
- **Tests:**
  - Validate limit and sort combined behavior.
  - Schema consistency across multiple items.

### 5.6 Get All Categories
- **Endpoint:** `{{baseurl}}/products/categories`
- **Tests:**
  - Assert response is a non-empty array.
  - Validate array length (expected 4).
  - Confirm string-based schema validation for category names.

### 5.7 Add Product
- **Method:** POST  
- **Endpoint:** `{{baseurl}}/products`  
- **Body Example:**
  ```json
  {
    "title": "{{title}}",
    "price": {{price}},
    "description": "{{description}}",
    "category": "{{category}}",
    "image": "{{image}}"
  }
  ```
- **Tests:**
  - Status code `201`.
  - Validate that response includes created fields.
  - JSON Schema validation for product object.

### 5.8 Update Product
- **Method:** PUT  
- **Endpoint:** `{{baseurl}}/products/{{id}}`
- **Tests:**
  - Check updated fields match input.
  - Schema validation and data integrity verification.

### 5.9 Partial Update Product
- **Method:** PATCH  
- **Endpoint:** `{{baseurl}}/products/{{id}}`
- **Tests:**
  - Validate partial update reflected in response.
  - Schema compliance.

### 5.10 Delete Product
- **Method:** DELETE  
- **Endpoint:** `{{baseurl}}/products/{{id}}`
- **Tests:**
  - Confirm product is removed (valid `id` returned).
  - Schema validation for deleted resource.

---

## 6. Getting Started

### Importing into Postman
1. Open Postman → **Import**.  
2. Choose `Products.postman_collection.json`.  
3. Set environment variables (`baseurl`, `id`, `title`, `price`, etc.).

### Installing CLI Tools
```bash
npm install -g newman
npm install -g postman-cli
```

---

## 7. Running Tests

### Postman CLI
```bash
postman collection run Products.postman_collection.json
```

### Newman CLI
```bash
newman run Products.postman_collection.json
```

With environment file:
```bash
newman run Products.postman_collection.json -e products_env.json
```

---

## 8. Jenkins CI Integration

**Jenkinsfile Example:**
```groovy
pipeline {
    agent any
    stages {
        stage('Run Product API Tests') {
            steps {
                sh 'newman run Products.postman_collection.json --reporters cli,html --reporter-html-export reports/products-report.html'
            }
        }
    }
    post {
        always {
            archiveArtifacts artifacts: 'reports/*.html', fingerprint: true
        }
    }
}
```

This automates test execution and publishes detailed HTML reports post-build.

---

## 9. Exporting Reports
Generate CLI, JSON, and HTML reports:
```bash
newman run Products.postman_collection.json -r cli,html,json --reporter-html-export reports/products-report.html
```

Reports can be integrated into Jenkins for artifact archiving or shared for QA validation.

---

## 10. Schema Validation Summary

| Schema | Key Fields | Description |
|---------|-------------|-------------|
| `productSchema` | `id`, `title`, `price`, `description`, `category`, `image`, `rating` | Used across GET endpoints. |
| `ratingSchema` | `rate`, `count` | Nested schema validation. |
| `categorySchema` | Array of strings | For validating category endpoint. |

---

## 11. Recommendations
- Add **negative test cases** for invalid IDs, malformed JSON, and unauthorized access.  
- Include **response time validations** (`<1000 ms`).  
- Create a **data-driven iteration file** for batch testing via CSV/JSON.  
- Organize requests under folders (e.g., “GET APIs”, “Mutations”).  

---

## 12. References
- [Postman CLI Documentation](https://learning.postman.com/docs/postman-cli/postman-cli-overview/)  
- [Newman CLI Documentation](https://www.npmjs.com/package/newman)  
- [Fake Store API Docs](https://fakestoreapi.com/docs)  
- [JSON Schema Guide](https://json-schema.org/)
