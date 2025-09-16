# Employee Management System

A Spring Boot-based Employee Management System with REST API endpoints for managing employee data.

## Technologies Used

- **Java 21**
- **Spring Boot 3.5.5**
- **Spring Data JPA**
- **MySQL Database**
- **Maven** for dependency management

## Project Structure

```
src/
├── main/
│   ├── java/
│   │   └── com/tharuwitharana/employeemngsys/
│   │       ├── EmployeemngsysApplication.java    # Main application class
│   │       ├── EmployeeResource.java             # REST controller
│   │       ├── model/
│   │       │   └── Employee.java                 # Employee entity
│   │       ├── repo/
│   │       │   └── EmployeeRepo.java             # Repository interface
│   │       ├── service/
│   │       │   └── EmployeeService.java          # Business logic
│   │       └── exception/
│   │           └── UserNotFoundException.java    # Custom exception
│   └── resources/
└── test/
```

## Features

- Employee CRUD operations
- RESTful API endpoints
- JPA/Hibernate for database operations
- MySQL database integration
- Exception handling

## Getting Started

### Prerequisites

- Java 21 or higher
- Maven 3.6+
- MySQL database

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd employeemngsys
```

2. Configure your MySQL database connection in `application.properties`

3. Build the project:
```bash
mvn clean install
```

4. Run the application:
```bash
mvn spring-boot:run
```

The application will start on `http://localhost:8080`

## API Endpoints

- `GET /employees` - Get all employees
- `GET /employees/{id}` - Get employee by ID
- `POST /employees` - Create new employee
- `PUT /employees/{id}` - Update employee
- `DELETE /employees/{id}` - Delete employee

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-feature`)
3. Commit your changes (`git commit -am 'Add new feature'`)
4. Push to the branch (`git push origin feature/new-feature`)
5. Create a Pull Request

## License

This project is open source and available under the [MIT License](LICENSE).
