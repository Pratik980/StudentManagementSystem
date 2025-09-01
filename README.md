# StudentManagementSystem

A comprehensive JavaFX-based Student Management System that provides functionality for managing students, teachers, attendance, and various administrative tasks.

## Features

- **Student Management**: Add, edit, and manage student information
- **Teacher Management**: Handle teacher profiles and details
- **Attendance Tracking**: Record and manage student attendance
- **Admin Dashboard**: Administrative controls and oversight
- **Library Management**: Track library resources and borrowing
- **Counselling System**: Manage student counselling sessions
- **Report Generation**: Generate various reports and analytics
- **Question Management**: Handle academic questions and assessments

## Technology Stack

- **Java**: Core programming language
- **JavaFX**: User interface framework
- **Maven**: Build and dependency management
- **FXML**: UI layout and design

## Getting Started

### Prerequisites

- Java 11 or higher
- Maven 3.6 or higher

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/Pratik980/StudentManagementSystem.git
   ```

2. Navigate to the project directory:
   ```bash
   cd StudentManagementSystem
   ```

3. Build the project:
   ```bash
   mvn clean compile
   ```

4. Run the application:
   ```bash
   mvn javafx:run
   ```

## Project Structure

```
src/
├── main/
│   ├── java/
│   │   └── com/example/studentmangementsystem/
│   │       ├── controllers/          # JavaFX controllers
│   │       ├── models/              # Data models
│   │       └── Main.java            # Application entry point
│   └── resources/
│       └── com/example/studentmangementsystem/
│           └── *.fxml               # FXML UI files
```

## Usage

1. Launch the application
2. Login with appropriate credentials
3. Navigate through different modules based on your role (Admin, Teacher, Student)
4. Use the various forms and dashboards to manage data

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## License

This project is licensed under the MIT License.