# Library Management System

A simple Java-based application for managing library items such as books, DVDs, and magazines.

## Features

- Add new library items (Books, DVDs, Magazines)
- Remove existing items
- Search for items by title or author
- Display all items in the library

## Technologies Used

- Java
- Maven for build management

## Prerequisites

- Java Development Kit (JDK) 8 or higher
- Apache Maven

## How to Run

1. Clone the repository:
   ```
   git clone https://github.com/Dhaneshkoli/LibraryManagementSystem.git
   ```

2. Navigate to the project directory:
   ```
   cd LibraryManagementSystem
   ```

3. Compile the project:
   ```
   mvn clean compile
   ```

4. Run the application:
   ```
   java -cp target/classes com.library.app.LibraryApp
   ```

## Project Structure

- `src/main/java/com/library/app/` - Main application class
- `src/main/java/com/library/model/` - Model classes for library items
- `src/main/java/com/library/service/` - Service class for library operations
- `pom.xml` - Maven configuration file

## Contributing

Feel free to fork the repository and submit pull requests for improvements.

## License

This project is open-source. See the license file for details (if applicable).