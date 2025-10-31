# Assignment Portal

A comprehensive web-based assignment management system built with Spring Boot, featuring role-based access control for students and teachers. This portal streamlines the process of assignment creation, submission, and evaluation in educational institutions.

## Features

### For Teachers
- 📝 Create and manage assignments
- 📚 Organize assignments by classrooms
- 📊 View and grade student submissions
- 👥 Manage classroom rosters
- 📄 Download submitted assignments
- ⏰ Set assignment deadlines

### For Students
- 📋 View assigned tasks by classroom
- 📤 Submit assignments with file uploads
- ✅ Track submission status
- 📈 View grades and feedback
- 🔔 Assignment notifications

### System Features
- 🔐 Secure JWT-based authentication
- 👤 Role-based access control (RBAC)
- 📁 File upload and management
- 🗃️ PostgreSQL database integration
- 📖 API documentation with Swagger/OpenAPI
- ✨ RESTful API architecture

## Technologies Used

- **Backend Framework**: Spring Boot 3.3.1
- **Security**: Spring Security with JWT
- **Database**: PostgreSQL
- **ORM**: Spring Data JPA
- **API Documentation**: SpringDoc OpenAPI 3
- **Build Tool**: Maven
- **Java Version**: 17
- **Additional Libraries**:
  - Lombok for boilerplate reduction
  - Spring Validation
  - Spring Dotenv for environment variables

## Architecture

```
assignment-portal/
├── src/
│   ├── main/
│   │   ├── java/com/example/schoolportal/
│   │   │   ├── controller/          # REST API endpoints
│   │   │   │   ├── AuthController.java
│   │   │   │   ├── StudentController.java
│   │   │   │   └── TeacherController.java
│   │   │   ├── dto/                 # Data Transfer Objects
│   │   │   ├── exception/           # Custom exceptions & handlers
│   │   │   ├── model/               # Entity classes
│   │   │   │   ├── Assignment.java
│   │   │   │   ├── Classroom.java
│   │   │   │   ├── Student.java
│   │   │   │   ├── Teacher.java
│   │   │   │   └── Submission.java
│   │   │   ├── repository/          # Data access layer
│   │   │   ├── security/            # JWT & Security config
│   │   │   └── service/             # Business logic
│   │   └── resources/
│   │       └── application.properties
│   └── test/
└── uploads/                          # File storage directory
```

## Getting Started

### Prerequisites

- Java 17 or higher
- Maven 3.6+
- PostgreSQL 12 or higher
- Git

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yaswanth65/AssignmentPortal.git
   cd AssignmentPortal
   ```

2. **Set up PostgreSQL Database**
   ```sql
   CREATE DATABASE assignment_portal;
   CREATE USER portal_user WITH PASSWORD 'your_password';
   GRANT ALL PRIVILEGES ON DATABASE assignment_portal TO portal_user;
   ```

3. **Configure Environment Variables**
   
   Create a `.env` file in the root directory:
   ```properties
   DB_URL=jdbc:postgresql://localhost:5432/assignment_portal
   DB_USERNAME=portal_user
   DB_PASSWORD=your_password
   JWT_SECRET=your_jwt_secret_key_here_make_it_long_and_secure
   JWT_EXPIRATION=86400000
   ```

4. **Update application.properties** (if not using .env)
   
   Edit `src/main/resources/application.properties`:
   ```properties
   spring.datasource.url=${DB_URL}
   spring.datasource.username=${DB_USERNAME}
   spring.datasource.password=${DB_PASSWORD}
   
   spring.jpa.hibernate.ddl-auto=update
   spring.jpa.show-sql=true
   spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect
   
   jwt.secret=${JWT_SECRET}
   jwt.expiration=${JWT_EXPIRATION}
   
   spring.servlet.multipart.max-file-size=10MB
   spring.servlet.multipart.max-request-size=10MB
   ```

5. **Build the project**
   ```bash
   ./mvnw clean install
   ```

6. **Run the application**
   ```bash
   ./mvnw spring-boot:run
   ```

   Or using Maven wrapper (Windows):
   ```cmd
   mvnw.cmd spring-boot:run
   ```

7. **Access the application**
   - API Base URL: `http://localhost:8080`
   - Swagger UI: `http://localhost:8080/swagger-ui.html`
   - API Docs: `http://localhost:8080/v3/api-docs`

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user (student/teacher)
- `POST /api/auth/login` - Login and receive JWT token

### Student Endpoints
- `GET /api/students/assignments` - View all assignments
- `GET /api/students/assignments/{id}` - View specific assignment
- `POST /api/students/assignments/{id}/submit` - Submit assignment
- `GET /api/students/submissions` - View own submissions
- `GET /api/students/classrooms` - View enrolled classrooms

### Teacher Endpoints
- `POST /api/teachers/assignments` - Create new assignment
- `PUT /api/teachers/assignments/{id}` - Update assignment
- `DELETE /api/teachers/assignments/{id}` - Delete assignment
- `GET /api/teachers/assignments` - View all created assignments
- `GET /api/teachers/submissions` - View all submissions
- `POST /api/teachers/submissions/{id}/grade` - Grade submission
- `POST /api/teachers/classrooms` - Create classroom
- `POST /api/teachers/classrooms/{id}/students` - Add students to classroom

## Database Schema

### Users
- Authentication and user management
- Role-based access (STUDENT, TEACHER)

### Classrooms
- Virtual classrooms for organizing students
- Many-to-many relationship with students

### Assignments
- Created by teachers
- Associated with classrooms
- Due dates and descriptions

### Submissions
- Student submissions for assignments
- File attachments
- Grading and feedback

## Security

- JWT-based authentication
- Password encryption using BCrypt
- Role-based authorization
- Secure file upload validation
- CORS configuration for frontend integration

## File Upload

The system supports file uploads for assignment submissions:
- Maximum file size: 10MB
- Stored in `uploads/` directory
- Organized by student and assignment

## Development

### Running Tests
```bash
./mvnw test
```

### Building for Production
```bash
./mvnw clean package -DskipTests
java -jar target/schoolportal-0.0.1-SNAPSHOT.jar
```

### Code Quality
- Uses Lombok to reduce boilerplate
- Exception handling with @ControllerAdvice
- Input validation with Bean Validation
- RESTful API design principles

## Deployment

### Docker (Optional)

Create a `Dockerfile`:
```dockerfile
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
COPY target/schoolportal-0.0.1-SNAPSHOT.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

Build and run:
```bash
docker build -t assignment-portal .
docker run -p 8080:8080 assignment-portal
```

### Cloud Deployment (Render, Heroku, AWS)

1. Ensure PostgreSQL database is provisioned
2. Set environment variables in your cloud platform
3. Deploy using platform-specific methods
4. Configure domain and SSL if needed

## Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `DB_URL` | PostgreSQL connection URL | Yes |
| `DB_USERNAME` | Database username | Yes |
| `DB_PASSWORD` | Database password | Yes |
| `JWT_SECRET` | Secret key for JWT signing | Yes |
| `JWT_EXPIRATION` | Token expiration time (ms) | Yes |

## API Documentation

Once the application is running, visit:
- Swagger UI: `http://localhost:8080/swagger-ui.html`
- OpenAPI JSON: `http://localhost:8080/v3/api-docs`

## Troubleshooting

### Common Issues

**Database Connection Failed**
- Verify PostgreSQL is running
- Check connection string in `.env` or `application.properties`
- Ensure database exists and credentials are correct

**File Upload Failed**
- Check `uploads/` directory exists and has write permissions
- Verify file size is within limits (10MB)
- Check available disk space

**JWT Token Invalid**
- Ensure `JWT_SECRET` is set correctly
- Token might be expired (default 24 hours)
- Re-login to get a new token

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## Future Enhancements

- [ ] Email notifications for new assignments
- [ ] Real-time chat between students and teachers
- [ ] Assignment analytics and statistics
- [ ] Multi-language support
- [ ] Mobile application
- [ ] Plagiarism detection
- [ ] Calendar integration
- [ ] Batch grading functionality

## License

This project is open source and available under the MIT License.

## Support

For issues, questions, or contributions, please open an issue in the GitHub repository.

---

**Built with ❤️ using Spring Boot**
