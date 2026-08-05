# DepoQuick 📦

**DepoQuick** is a full-stack web application designed to manage the reservation and administration of storage units. The system allows users to browse available units, manage reservations, handle promotions, and perform administrative operations through a layered architecture built with **ASP.NET Core** and **Blazor**.

The project was developed following **SOLID principles** and modern software engineering practices, focusing on maintainability, scalability, and separation of responsibilities.

---

## Architecture

The application follows a layered architecture composed of:

- **Web Application** – User interface, components, and client-side interaction using Blazor.
- **Business Logic** – Domain services, business rules, validations, and application workflows.
- **Data Access** – Entity Framework Core persistence layer and repository-based data access.
- **Domain** – Core entities, enums, interfaces, and business models.

The architecture promotes low coupling, high cohesion, and dependency inversion through interface-based design.

---

## Tech Stack

### Backend

- C#
- .NET
- ASP.NET Core
- Entity Framework Core
- SQL Server
- REST Services

### Frontend

- Blazor
- HTML5
- CSS3
- JavaScript

### DevOps & Tools

- Docker
- Git & GitHub
- DBeaver
- Visual Studio / JetBrains Rider

---

## Key Features

- Storage unit management
- Reservation management
- Availability calendar
- Promotion management
- User administration
- Business rule validation
- Entity Framework Core migrations
- SQL Server persistence
- Responsive web interface
- Separation between domain, business, and data layers

---

## Main Entities

The system manages the following main domain concepts:

### Storage Units

Allows administrators to create and manage available storage spaces with information such as:

- Storage area type
- Size category
- Climate control availability
- Availability dates
- Active promotions

### Reservations

Users can manage storage reservations according to:

- Available dates
- Selected storage unit
- Applied promotions
- Reservation status

### Promotions

The system supports promotional rules associated with storage units, allowing administrators to define discounts and special offers.

---

## Software Engineering Practices

- SOLID Principles
- Layered Architecture
- Repository Pattern
- Dependency Injection
- Entity Framework Core ORM
- Domain-driven design concepts
- Separation of Concerns
- Clean Code conventions
- Object-Oriented Programming principles

---

## Database

The application uses **SQL Server** as the persistence layer.

Database management is handled through:

- Entity Framework Core
- Code First approach
- Migrations
- Entity relationships configuration
- Fluent API mappings

---

## Deployment

The application can be executed using Docker containers.

### Requirements

- Docker Desktop
- SQL Server container
- .NET SDK

### Run the application

1. Create and start the SQL Server container.
2. Configure the database connection string.
3. Apply Entity Framework migrations.
4. Run the ASP.NET Core application.

After deployment:

- **Application:** http://localhost:xxxx
- **Database:** SQL Server instance

---

## Project Highlights

- Full-stack application developed with .NET and Blazor
- Layered architecture following SOLID principles
- Entity Framework Core with SQL Server
- Reservation management system
- Storage availability management
- Promotion system
- Docker-based development environment
- Clean separation between business logic and persistence
- Object-oriented design

---

## Academic Context

Developed as part of the **Application Design II** course at **Universidad ORT Uruguay**, applying software architecture principles, object-oriented programming, database design, and modern web development practices to build a complete management system.
