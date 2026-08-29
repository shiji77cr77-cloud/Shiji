# Vehicle Service Management System

A desktop-based Vehicle Service Management System developed using Java Swing and MySQL. The application manages customers, vehicles, mechanics, service bookings, service tracking, and billing.

## Technologies Used

- Java 21
- Java Swing / AWT
- MySQL
- JDBC
- Maven
- Object-Oriented Programming (OOP)
- DAO Design Pattern
- MVC-like Architecture
- Data Structures and Algorithms (DSA)

## Key Features

- Admin and customer login
- Customer management
- Vehicle management
- Mechanic management
- Service booking
- Service tracking
- Billing management
- MySQL database integration
- Queue-based service request handling
- Customer searching
- Bill sorting using Merge Sort

## Project Structure

src/
├── model/       # Entity/model classes
├── dao/         # JDBC and DAO classes
├── gui/         # Java Swing user interface
├── dsa/         # Queue, searching and sorting implementations
└── Main.java    # Application entry point

database.sql     # Database schema and sample data
pom.xml          # Maven configuration

## How to Run

### Prerequisites

- JDK 21
- MySQL Server
- MySQL Workbench
- IntelliJ IDEA

### Setup

1. Clone or download this repository.
2. Open `database.sql` in MySQL Workbench.
3. Execute the SQL script.
4. Open `src/dao/DBConnection.java`.
5. Update the MySQL username and password with your local credentials.
6. Open the project in IntelliJ IDEA.
7. Set the project SDK to Java 21.
8. Maven will download the required MySQL Connector/J dependency.
9. Run `Main.java`.

## Database

The project uses MySQL for storing:

- Customer information
- Vehicle information
- Mechanic information
- Service details
- Booking information
- Billing information

## DSA Concepts

- **Queue** – FIFO-based service request handling
- **Linear Search** – Customer searching
- **Merge Sort** – Bill/date sorting

## Notes

This project was developed as an academic project to demonstrate Java, database connectivity, OOP, DAO, GUI development, and DSA concepts.

For production use, authentication should use secure password hashing and database credentials should be stored securely.
