# 🎫 Event Ticket Platform

[![Java](https://img.shields.io/badge/Java-21-orange.svg)](https://openjdk.java.net/projects/jdk/21/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.4.4-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Latest-blue.svg)](https://www.postgresql.org/)
[![Keycloak](https://img.shields.io/badge/Keycloak-Latest-purple.svg)](https://www.keycloak.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A robust, enterprise-grade **Event Ticket Management Platform** built with Spring Boot 3, featuring secure authentication, QR code generation, real-time validation, and comprehensive event management capabilities.

## 🚀 Features

### 🎭 **Event Management**
- **Create & Manage Events**: Organizers can create, update, and delete events with comprehensive details
- **Event Lifecycle**: Support for draft, published, and archived event states
- **Venue & Scheduling**: Manage event locations, start/end times, and sales windows
- **Staff Management**: Assign staff members to events for operational support

### 🎟️ **Ticket System**
- **Flexible Ticket Types**: Multiple pricing tiers with custom descriptions and availability limits
- **Dynamic Pricing**: Set different prices for various ticket categories
- **Inventory Management**: Real-time tracking of available tickets with sold-out protection
- **Purchase Flow**: Seamless ticket purchasing experience for attendees

### 🔐 **Security & Authentication**
- **OAuth2/JWT Integration**: Secure authentication using Keycloak identity provider
- **Role-Based Access Control**: Separate permissions for organizers, attendees, and staff
- **JWT Token Validation**: Stateless authentication with automatic user provisioning
- **Secure API Endpoints**: Protected routes with proper authorization

### 📱 **QR Code Technology**
- **Unique QR Codes**: Each ticket generates a unique, scannable QR code
- **Real-time Validation**: Instant ticket verification at event entry
- **Multiple Validation Methods**: Support for both QR code scanning and manual validation
- **Status Tracking**: Monitor QR code usage and validation history

### 🔍 **Search & Discovery**
- **Public Event Catalog**: Browse and search published events
- **Advanced Filtering**: Find events by location, date, or keywords
- **Pagination Support**: Efficient browsing of large event collections
- **Event Details**: Comprehensive information display for potential attendees

### 📊 **User Management**
- **Organizer Dashboard**: Complete control over event creation and management
- **Attendee Profiles**: Track purchased tickets and event history
- **Staff Assignment**: Manage event personnel and access permissions
- **User Provisioning**: Automatic user account creation from JWT tokens

## 🏗️ Architecture

### **Technology Stack**
- **Backend**: Spring Boot 3.4.4 with Java 21
- **Database**: PostgreSQL with JPA/Hibernate
- **Authentication**: Keycloak OAuth2 Resource Server
- **Security**: Spring Security with JWT validation
- **Build Tool**: Maven with MapStruct for object mapping
- **Containerization**: Docker Compose for development environment

### **Core Components**
```
src/main/java/com/devtiro/tickets/
├── controllers/          # REST API endpoints
├── services/            # Business logic implementation
├── repositories/        # Data access layer
├── entities/            # JPA domain models
├── dtos/               # Data transfer objects
├── mappers/            # Object mapping utilities
├── config/             # Configuration classes
├── filters/            # Security and request filters
└── exceptions/         # Custom exception handling
```

### **Key Design Patterns**
- **Layered Architecture**: Clear separation of concerns
- **DTO Pattern**: Efficient data transfer between layers
- **Repository Pattern**: Abstracted data access
- **Service Layer**: Centralized business logic
- **Exception Handling**: Comprehensive error management

## 🚀 Quick Start

### **Prerequisites**
- Java 21 or higher
- Maven 3.6+
- Docker and Docker Compose
- PostgreSQL (optional, H2 for testing)

### **1. Clone the Repository**
```bash
git clone <repository-url>
cd backend
```

### **2. Start Infrastructure Services**
```bash
docker-compose up -d
```

This will start:
- **PostgreSQL** database on port 5432
- **Keycloak** identity provider on port 9090
- **Adminer** database management on port 8888

### **3. Configure Keycloak**
1. Access Keycloak at `http://localhost:9090`
2. Login with `admin/admin`
3. Create a new realm called `event-ticket-platform`
4. Configure OAuth2 clients and users

### **4. Run the Application**
```bash
./mvnw spring-boot:run
```

The application will start on port 8080 with the following endpoints available:
- **API Base**: `http://localhost:8080/api/v1`
- **Health Check**: `http://localhost:8080/actuator/health`

## 📚 API Documentation

### **Event Management**
```
POST   /api/v1/events                    # Create new event
GET    /api/v1/events                    # List organizer's events
GET    /api/v1/events/{id}              # Get event details
PUT    /api/v1/events/{id}              # Update event
DELETE /api/v1/events/{id}              # Delete event
```

### **Public Events**
```
GET    /api/v1/published-events          # Browse public events
GET    /api/v1/published-events/{id}    # View event details
GET    /api/v1/published-events?q={search} # Search events
```

### **Ticket Operations**
```
GET    /api/v1/tickets                   # List user's tickets
GET    /api/v1/tickets/{id}             # Get ticket details
GET    /api/v1/tickets/{id}/qr-codes    # Download QR code
POST   /api/v1/events/{id}/ticket-types/{typeId}/tickets # Purchase ticket
```

### **Ticket Validation**
```
POST   /api/v1/ticket-validations       # Validate ticket entry
```

### **Ticket Types**
```
POST   /api/v1/events/{id}/ticket-types # Create ticket type
PUT    /api/v1/ticket-types/{id}        # Update ticket type
DELETE /api/v1/ticket-types/{id}        # Delete ticket type
```

## 🔧 Configuration

### **Environment Variables**
```properties
# Database
spring.datasource.url=jdbc:postgresql://localhost:5432/postgres
spring.datasource.username=postgres
spring.datasource.password=changemeinprod!

# JWT Configuration
spring.security.oauth2.resourceserver.jwt.issuer-uri=http://localhost:9090/realms/event-ticket-platform

# JPA Settings
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

### **Database Schema**
The application automatically creates the following tables:
- `events` - Event information and metadata
- `ticket_types` - Available ticket categories
- `tickets` - Individual ticket instances
- `qr_codes` - Generated QR codes for tickets
- `ticket_validations` - Entry validation records
- `users` - User accounts and profiles

## 🧪 Testing

### **Run Tests**
```bash
./mvnw test
```

### **Test Coverage**
The project includes comprehensive test coverage for:
- Unit tests for services and controllers
- Integration tests for API endpoints
- Security configuration validation
- Exception handling scenarios

## 🚀 Deployment

### **Production Build**
```bash
./mvnw clean package -DskipTests
```

### **Docker Deployment**
```bash
docker build -t event-ticket-platform .
docker run -p 8080:8080 event-ticket-platform
```

### **Environment Considerations**
- Update database connection strings for production
- Configure proper Keycloak realm and client settings
- Set appropriate JWT issuer URIs
- Enable production-grade security measures

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guidelines](CONTRIBUTING.md) for details.

### **Development Setup**
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests for new functionality
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

- **Issues**: Report bugs and feature requests via GitHub Issues
- **Documentation**: Check the code comments and API documentation
- **Community**: Join our discussions and share your experiences

## 🔮 Roadmap

- [ ] **Mobile App Integration**: Native mobile applications
- [ ] **Payment Processing**: Stripe/PayPal integration
- [ ] **Analytics Dashboard**: Event performance metrics
- [ ] **Email Notifications**: Automated communication system
- [ ] **Multi-language Support**: Internationalization
- [ ] **API Rate Limiting**: Enhanced security and performance
- [ ] **WebSocket Support**: Real-time updates and notifications

---

**Built with ❤️ using Spring Boot and modern Java technologies**

*Transform your events with our comprehensive ticket management platform!* 