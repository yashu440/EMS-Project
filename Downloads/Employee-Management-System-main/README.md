# Employee Management System using Java Swing, JDBC & MySQL

![Home Screen](screenshots/home.png)

This is a desktop-based Employee Management System developed using Java Swing, JDBC, and MySQL. It provides a user-friendly graphical interface to manage employee records efficiently.

The application demonstrates Java Swing GUI development, JDBC database connectivity, CRUD (Create, Read, Update, Delete) operations, and basic input validation.

## Features

- Add Employee
- Search Employee by ID
- Update Employee Details
- Delete Employee
- Display Employee Records in JTable
- Input Validation
- MySQL Database Integration using JDBC

## Technologies Used

- Java
- Java Swing
- JDBC
- MySQL Database
- VS Code


## Project Structure

- **CreateConnection.java** – Establishes the database connection.
- **Employee.java** – Stores employee information.
- **Operations.java** – Contains CRUD operations.
- **Query.java** – Stores SQL queries.
- **Window.java** – Main GUI of the application.


## How to Run

1. Clone the repository:
```bash
git clone https://github.com/yashu440/EMS-Project.git
```
2. Open the project in VS Code or your preferred Java IDE.

3. Create the MySQL database and import the SQL script.

4. Update the database credentials in `CreateConnection.java`.

5. Add the MySQL Connector/J library to the project.

6. Run `Window.java`.

## Screenshots

### Home Screen

![Home Screen](screenshots/home.png)

### Search Employee

![Search Employee](screenshots/search.png)

### Update Employee

![Update Employee](screenshots/update.png)


## Future Improvements

- Export employee data
- Login authentication
- Advanced search options


## Note

This project was developed for learning Java Swing, JDBC, and MySQL concepts. It can be further enhanced by adding features such as user authentication, report generation, and advanced search functionality.

## Author 

**S. Yaswanth**
