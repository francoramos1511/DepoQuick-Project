# DepoQuick 📦

**DepoQuick** is a full-stack web application designed to manage the reservation and administration of storage units. The system allows clients to search and reserve available storage spaces, while administrators can manage storage units, promotions, and platform information.

The project was developed following **object-oriented programming principles** and modern software design practices, focusing on maintainability, scalability, and separation of responsibilities.

---

## Architecture

The application follows a layered architecture composed of:

- **Presentation Layer** – Blazor components responsible for user interaction and interface rendering.
- **Business Logic Layer** – Application services, business rules, validations, and workflows.
- **Data Access Layer** – Entity Framework Core implementation for database persistence.
- **Domain Layer** – Core business entities, interfaces, enumerations, and domain models.

The architecture promotes low coupling, high cohesion, and separation of concerns through interface-based design.

---

## Tech Stack

### Backend

- C#
- .NET
- ASP.NET Core
- Entity Framework Core
- SQL Server

### Frontend

- Blazor
- HTML5
- CSS3
- JavaScript

### Development Tools

- Git & GitHub
- Docker (SQL Server container)
- DBeaver
- Visual Studio / JetBrains Rider

---

## User Roles

The system defines two main user roles:

### Administrator

Administrators are responsible for managing the platform, including:

- Storage unit management
- Promotion management
- Availability configuration
- Administration of system information

### Client

Clients can interact with the platform to:

- Browse available storage units
- Check availability
- Create reservations
- Manage their bookings
- Access their personal information

---

## Key Features

- Storage unit management
- Reservation management
- Availability control
- Promotion management
- User management
- Administrator and client functionalities
- Business rule validation
- Entity Framework Core persistence
- Database migrations
- Separation between domain, business logic, and data access layers

---

## Main Domain Entities

### Storage Units

Represents the available storage spaces in the system.

Each unit contains information such as:

- Storage area type
- Size category
- Climate control availability
- Availability dates
- Associated promotions

### Reservations

Allows clients to reserve storage units based on availability.

The reservation process considers:

- Selected storage unit
- Reservation dates
- Client information
- Applied promotions

### Promotions

Allows administrators to define promotional benefits associated with storage units.

---

## Software Engineering Practices

- Object-Oriented Programming
- SOLID Principles
- Layered Architecture
- Dependency Injection
- Repository Pattern
- Entity Framework Core ORM
- Separation of Concerns
- Domain Modeling
- Clean Code practices

---

## Database

The application uses **SQL Server** as the persistence layer.

Database management is implemented using:

- Entity Framework Core
- Code First approach
- Database migrations
- Entity relationships configuration
- Fluent API mappings

---

## Execution Environment

The application is designed to run in a local development environment.

### Requirements

- .NET SDK
- SQL Server
- Entity Framework Core Tools
- Visual Studio / JetBrains Rider

### Run the application

1. Configure the SQL Server connection string.
2. Create the database using Entity Framework Core migrations.
3. Apply the migrations.
4. Run the application from the development environment.

The application runs locally using the configured development server.

---

## Project Highlights

- Full-stack web application developed with ASP.NET Core and Blazor
- Layered architecture following software design principles
- Object-oriented design applying SOLID principles
- Entity Framework Core with SQL Server persistence
- Storage reservation management system
- Administrator and client functionalities
- Domain-driven modeling
- Repository-based data access
- Local development environment

---

## Academic Context

Developed as part of the **Application Design I** course at **Universidad ORT Uruguay**, applying object-oriented programming concepts, software design principles, database modeling, and layered architecture practices to design and implement a complete web application.
