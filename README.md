# Product Management System

A Java backend CRUD web application built with **Spring Boot**, **Spring Data JPA** and **MySQL**, with **Thymeleaf** pages for the user interface. It lets you add, view, edit and delete products stored in a MySQL database.

Built as the hands-on project of the **Tech4All Java Backend Development Program (Cognizant)**, Oct–Nov 2026.

## Features

- Create a new product through a form
- View all products in a list
- Edit an existing product
- Delete a product
- Data stored in a MySQL database using Spring Data JPA

## Tech Stack

| Layer | Technology |
|-------|------------|
| Language | Java 17 |
| Framework | Spring Boot (Spring MVC) |
| Persistence | Spring Data JPA |
| Database | MySQL |
| View | Thymeleaf (HTML) |
| Build tool | Maven |
| Other | Lombok |

## Project Structure

```
src/main/java/com/example/demo
├── controller    # Handles web requests (ProductCtrl)
├── service       # Business logic (ProductService, ProductServiceImpl)
├── repository    # Database access (ProductRepository)
└── entity        # JPA entity mapped to the database table (Product)

src/main/resources
├── templates     # Thymeleaf pages: products, new_product, edit_product
└── application.properties
```

The app follows a layered architecture: **Controller → Service → Repository → Database**.

## How to Run Locally

### Prerequisites

- JDK 17 or higher
- MySQL installed and running
- Maven (or use the included `mvnw` wrapper)

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/pranalibhale7/project-management-system.git
   cd project-management-system
   ```

2. **Create the database** in MySQL (use the name that appears in your `spring.datasource.url`):
   ```sql
   CREATE DATABASE your_database_name;
   ```

3. **Configure the database connection** in `src/main/resources/application.properties`:
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/your_database_name
   spring.datasource.username=your_mysql_username
   spring.datasource.password=your_password
   ```
   Replace the placeholder values with your own MySQL details.

4. **Run the application**
   ```bash
   ./mvnw spring-boot:run
   ```
   On Windows you can use `mvnw.cmd spring-boot:run`, or run `Pms1Application` from your IDE.

5. **Open in your browser:** [http://localhost:8080](http://localhost:8080)

## What I Learned

- Building a layered Spring Boot application (controller, service, repository, entity)
- Mapping Java classes to MySQL tables with JPA
- Rendering server-side pages with Thymeleaf
- Connecting a Spring Boot app to a MySQL database

## Author

**Pranali Bhale**
BCA Student, IPS Academy, Indore

[GitHub](https://github.com/pranalibhale7) | [LinkedIn](https://www.linkedin.com/in/pranalibhale) | pranalibhale7@gmail.com
