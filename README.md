# Payment Management System

A RESTful web service for managing payment transactions using JAX-RS (Jersey) and MySQL.

## Features

- **Create Payment**: Add new payment records with customer details
- **Read Payments**: Retrieve all payment records in HTML table format
- **Update Payment**: Modify existing payment information
- **Delete Payment**: Remove payment records by ID

## Technology Stack

- **Java 8**
- **JAX-RS (Jersey 1.19.4)** - RESTful web services
- **MySQL 8.0.19** - Database
- **Maven** - Build tool and dependency management
- **GSON 2.2.3** - JSON processing
- **Jsoup 1.8.1** - XML parsing

## Project Structure

```
Payment_Managements/
├── src/
│   ├── com/
│   │   └── PaymentService.java       # REST API endpoints
│   └── model/
│       └── Payment.java               # Database operations
├── WebContent/
│   ├── WEB-INF/
│   │   ├── web.xml                    # Web app configuration
│   │   └── lib/                       # Libraries
│   └── META-INF/
└── pom.xml                            # Maven configuration
```

## API Endpoints

Base URL: `http://localhost:8080/Payment_Managements/PayManage`

### GET /Payment/
Retrieve all payment records in HTML table format.

**Response**: HTML table with payment data

### POST /Payment/
Create a new payment record.

**Content-Type**: `application/x-www-form-urlencoded`

**Parameters**:
- `Payment_customer_id`: Customer ID
- `Payment_customer_name`: Customer name
- `Payment_date`: Payment date
- `Payment_amount`: Payment amount
- `Payment_description`: Payment description

**Response**: Success/error message

### PUT /Payment/
Update an existing payment record.

**Content-Type**: `application/json`

**Body**:
```json
{
  "Payment_id": "1",
  "Payment_customer_id": "C001",
  "Payment_customer_name": "John Doe",
  "Payment_date": "2026-02-01",
  "Payment_amount": "1000.00",
  "Payment_description": "Monthly payment"
}
```

**Response**: Success/error message

### DELETE /Payment/
Delete a payment record.

**Content-Type**: `application/xml`

**Body**:
```xml
<Payment>
  <Payment_id>1</Payment_id>
</Payment>
```

**Response**: Success/error message

## Database Setup

1. Create a MySQL database named `pafprojecteletricity`
2. Create the `paymentapi` table:

```sql
CREATE TABLE paymentapi (
    Payment_id INT AUTO_INCREMENT PRIMARY KEY,
    Payment_customer_id VARCHAR(50) NOT NULL,
    Payment_customer_name VARCHAR(100) NOT NULL,
    Payment_date DATE NOT NULL,
    Payment_amount DECIMAL(10, 2) NOT NULL,
    Payment_description TEXT
);
```

3. Update database credentials in `src/model/Payment.java`:
   - Default: `localhost:3306`
   - Username: `root`
   - Password: (empty)

## Build and Run

### Prerequisites
- Java 8 or higher
- Maven 3.x
- MySQL Server
- Apache Tomcat or similar servlet container

### Build
```bash
mvn clean install
```

### Deploy
1. Build the WAR file: `mvn package`
2. Deploy the generated WAR file from `target/` directory to your servlet container
3. Access the application at: `http://localhost:8080/Payment_Managements/PayManage/Payment/`

## Development

### Compile
```bash
mvn compile
```

### Clean
```bash
mvn clean
```

### Package
```bash
mvn package
```

## License

This project is developed for educational purposes (SLIIT - PAF Module).
