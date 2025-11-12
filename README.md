# HMCTS DTS Developer Challenge

A comprehensive full-stack case management system developed for the HMCTS Digital Technology Services Developer Challenge. This system enables caseworkers to efficiently manage legal cases through a modern web interface with full CRUD operations.

## Project Overview

This solution demonstrates modern full-stack development practices with a Spring Boot REST API backend and Express.js frontend, designed specifically for the legal services domain.

### Key Features

- **Complete Case Management**: Create, view, update, and delete legal cases
- **Professional UI**: Built with GOV.UK Design System for consistency with government services
- **Robust Backend**: RESTful API with comprehensive validation and error handling
- **Modern Architecture**: Clean separation of concerns with proper testing strategies
- **Database Integration**: Persistent data storage with JPA/Hibernate
- **API Documentation**: Interactive Swagger/OpenAPI documentation

## Architecture

```
┌─────────────────────┐    HTTP API    ┌─────────────────────┐
│   Frontend (3100)   │ ──────────────▶│   Backend (4000)    │
│   Express.js        │                │   Spring Boot       │
│   Nunjucks + JS     │                │   REST API          │
│   GOV.UK Design     │                │   JPA/Hibernate     │
└─────────────────────┘                └─────────────────────┘
                                                   │
                                                   ▼
                                        ┌─────────────────────┐
                                        │     Database        │
                                        │   H2 (dev)          │
                                        │   PostgreSQL (prod) │
                                        └─────────────────────┘
```

## Repositories

This project is split across multiple repositories for better organization:

- **[Frontend Repository](https://github.com/d0uble-happiness/hmcts-dev-test-frontend)** - Express.js web application
- **[Backend Repository](https://github.com/d0uble-happiness/hmcts-dev-test-backend)** - Spring Boot REST API

## Case Management Features

### Case Properties
Each case in the system has the following attributes:
- **Case Number**: Unique alphanumeric identifier (e.g., "ABC12345")
- **Title**: Descriptive name for the case
- **Description**: Detailed case information (optional)
- **Status**: Current state (OPEN, IN_PROGRESS, CLOSED, CANCELLED)
- **Due Date**: When the case must be completed
- **Created Date**: Automatically set when case is created
- **Updated Date**: Automatically maintained on changes

### Available Operations
- **Create**: Add new cases with validation
- **Read**: View individual cases or browse all cases
- **Update**: Modify case details and status
- **Delete**: Remove cases with confirmation
- **Search**: Find specific cases by ID

## Tech Stack

### Backend
- **Java 21** - Modern Java with latest features
- **Spring Boot 3.5.5** - Production-ready application framework
- **Spring Data JPA** - Database abstraction and ORM
- **H2 Database** - In-memory database for development
- **PostgreSQL** - Production database option
- **SpringDoc OpenAPI** - API documentation
- **Bean Validation** - Input validation with annotations
- **Lombok** - Boilerplate code reduction

### Frontend
- **Node.js 18+** - JavaScript runtime
- **Express.js** - Web application framework
- **TypeScript** - Type-safe JavaScript
- **Nunjucks** - Server-side templating
- **GOV.UK Frontend** - Government design system
- **Webpack** - Module bundling and asset compilation

### Testing
- **JUnit 5** - Backend unit and integration testing
- **MockMvc** - Spring Boot testing utilities
- **Jest** - Frontend JavaScript testing
- **Codecept.js** - End-to-end functional testing

## Quick Start

### Prerequisites
- Java 21 or higher
- Node.js 18+ with yarn
- Git

### Running the Complete System

1. **Clone both repositories**:
   ```bash
   git clone https://github.com/steve-davey/hmcts-dev-test-backend.git
   git clone https://github.com/steve-davey/hmcts-dev-test-frontend.git
   ```

2. **Start the backend** (in backend directory):
   ```bash
   ./gradlew bootRun
   ```
   Backend will be available at http://localhost:4000

3. **Start the frontend** (in frontend directory):
   ```bash
   yarn install
   yarn start:dev
   ```
   Frontend will be available at http://localhost:3100

4. **Access the application**:
   - Web Interface: http://localhost:3100
   - API Documentation: http://localhost:4000/swagger-ui.html
   - H2 Database Console: http://localhost:4000/h2-console

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/cases` | Retrieve all cases |
| GET | `/cases/{id}` | Get specific case |
| POST | `/cases` | Create new case |
| PUT | `/cases/{id}` | Update existing case |
| DELETE | `/cases/{id}` | Delete case |
| GET | `/case-statuses` | Get available status values |

## Design Decisions

### Cases vs Tasks Terminology
The requirements mention both "tasks" and "cases". I chose to implement a **Case Management System** based on:

1. **Starter Code Context**: The provided backend template uses `ExampleCase` and case-related terminology
2. **Domain Appropriateness**: In legal services, "cases" are the primary work unit that caseworkers manage
3. **Real-world Alignment**: HMCTS deals with legal cases, making this terminology more natural

### Validation Strategy
- **Frontend Validation**: Immediate user feedback with client-side checks
- **Backend Validation**: Server-side validation using Bean Validation annotations
- **Database Constraints**: Data integrity enforcement at the database level

### Error Handling
- Comprehensive error responses with meaningful messages
- Proper HTTP status codes (400, 404, 409, 500)
- User-friendly error display in the frontend

## Testing Strategy

- **Unit Tests**: Test individual components and services
- **Integration Tests**: Test API endpoints with database interactions
- **Functional Tests**: End-to-end user workflow testing
- **Validation Tests**: Ensure data validation works correctly

## Future Enhancements

- User authentication and role-based access control
- Case assignment to specific caseworkers
- Document attachment capabilities
- Advanced search and filtering
- Email notifications for due dates
- Audit trail and logging
- Performance optimization for large datasets

## Development Notes

This project demonstrates:
- Clean architecture principles
- Comprehensive input validation
- Professional error handling
- Modern web development practices
- Government service design standards
- Full-stack integration patterns
- Testing best practices

## Requirements Compliance

This solution fully addresses the HMCTS DTS Developer Challenge requirements:

✅ **Backend Requirements**:
- Create, retrieve, update, delete cases
- All required properties (title, description, status, due date)
- Database persistence
- Input validation and error handling

✅ **Frontend Requirements**:
- User-friendly interface for all CRUD operations
- Professional design using GOV.UK standards
- Responsive and accessible design

✅ **Technical Requirements**:
- Comprehensive testing suite
- API documentation
- Clean, maintainable code structure
- Production-ready configuration

## Contact

For questions about this implementation, please refer to the individual repository README files or examine the code structure for detailed technical information.