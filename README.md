# E-commerce Application

A Java Swing-based desktop e-commerce application with product management, user registration, shopping cart, and order history features.

## Features

- **User Management**: Secure user registration and login system
- **Product Catalog**: Browse and manage products with images
- **Shopping Cart**: Add/remove products and manage cart items
- **Order History**: View past orders and order details
- **Database Integration**: MySQL database for data persistence
- **Admin Dashboard**: Product management interface

## Technologies Used

- **Java 8+**: Core programming language
- **Swing**: GUI framework for desktop interface
- **MySQL**: Database management system
- **JDBC**: Database connectivity
- **NetBeans IDE**: Development environment

## Project Structure

```
EcommerceApp/
├── src/ecommerce/          # Java source code
│   ├── DashboardPage.java  # Main application interface
│   ├── LoginPage.java      # User authentication
│   ├── SignupPage.java     # User registration
│   ├── Database.java       # Database operations
│   └── Main.java          # Application entry point
├── product_images/         # Product image storage
├── order_history.txt      # Order export functionality
├── nbproject/             # NetBeans project configuration
└── build/                 # Compiled classes and build artifacts
```

## Installation

1. **Prerequisites**:
   - Java Development Kit (JDK 8 or later)
   - MySQL database server
   - NetBeans IDE (recommended)

2. **Database Setup**:
   ```sql
   CREATE DATABASE ecommerce_db;
   USE ecommerce_db;
   
   -- Database schema will be created automatically on first run
   ```

3. **Project Setup**:
   - Clone or download the project
   - Open in NetBeans IDE
   - Configure database connection in `Database.java`
   - Build and run the project

## Usage

1. **First Run**: The application will automatically create the database schema
2. **User Registration**: Create a new account via Signup page
3. **Login**: Use registered credentials to access the dashboard
4. **Shopping**: Browse products, add to cart, and place orders
5. **Admin**: Product management available in dashboard

## Configuration

Database connection settings are configured in `Database.java`:
- Host: localhost
- Port: 3306
- Database: ecommerce_db
- Username: root
- Password: (set in code)

## Screenshots

[Add application screenshots here]

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is open source and available under the MIT License.

## Support

For support and questions:
- For queries, please create an issue in this repository.

## Changelog

### Version 1.0
- Initial release
- User registration and login
- Product catalog management
- Shopping cart functionality
- Order history tracking