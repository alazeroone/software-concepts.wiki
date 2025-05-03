### JDBC (Java Database Connectivity) for Experts

#### Table of Contents
1. [Introduction](#introduction)
2. [Architecture](#architecture)
3. [Configuration](#configuration)
4. [Connection Management](#connection-management)
5. [Executing SQL Queries](#executing-sql-queries)
6. [Transaction Management](#transaction-management)
7. [Advanced Features](#advanced-features)
8. [Performance Optimization](#performance-optimization)
9. [Best Practices](#best-practices)
10. [Resources](#resources)

---

### Introduction
Java Database Connectivity (JDBC) is a Java API that enables Java applications to interact with databases. It provides methods to connect to the database, execute queries, and retrieve results, offering a standard approach for database access and manipulation.

### Architecture
JDBC architecture consists of several key components:

- **Driver Manager**: Manages a list of database drivers and establishes connections.
- **Driver**: Interface for database-specific drivers.
- **Connection**: Interface for establishing a connection to a database.
- **Statement**: Interface for executing SQL queries.
- **ResultSet**: Interface for retrieving query results.
- **PreparedStatement**: Interface for executing precompiled SQL queries with parameters.
- **CallableStatement**: Interface for executing stored procedures.

### Configuration
JDBC configuration involves setting up the JDBC driver and connection properties.

**Example Configuration (Java Properties):**
```properties
jdbc.url=jdbc:mysql://localhost:3306/mydb
jdbc.username=root
jdbc.password=password
jdbc.driverClassName=com.mysql.cj.jdbc.Driver
```

**Java Configuration:**
```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;

public class JDBCConfig {
    private static final String URL = "jdbc:mysql://localhost:3306/mydb";
    private static final String USER = "root";
    private static final String PASSWORD = "password";

    public static Connection getConnection() throws SQLException {
        return DriverManager.getConnection(URL, USER, PASSWORD);
    }
}
```

### Connection Management
Managing database connections efficiently is crucial for performance and resource management.

**Establishing a Connection:**
```java
try (Connection connection = JDBCConfig.getConnection()) {
    // Use the connection
} catch (SQLException e) {
    e.printStackTrace();
}
```

**Connection Pooling:**
Using a connection pool like HikariCP or Apache DBCP improves performance by reusing connections.

**HikariCP Example:**
```java
import com.zaxxer.hikari.HikariConfig;
import com.zaxxer.hikari.HikariDataSource;

import javax.sql.DataSource;

public class HikariCPConfig {
    private static HikariDataSource dataSource;

    static {
        HikariConfig config = new HikariConfig();
        config.setJdbcUrl("jdbc:mysql://localhost:3306/mydb");
        config.setUsername("root");
        config.setPassword("password");
        dataSource = new HikariDataSource(config);
    }

    public static DataSource getDataSource() {
        return dataSource;
    }
}
```

### Executing SQL Queries
JDBC provides various ways to execute SQL queries: `Statement`, `PreparedStatement`, and `CallableStatement`.

**Statement Example:**
```java
try (Connection connection = JDBCConfig.getConnection();
     Statement statement = connection.createStatement()) {
    String query = "SELECT * FROM my_table";
    ResultSet resultSet = statement.executeQuery(query);
    while (resultSet.next()) {
        // Process result set
    }
} catch (SQLException e) {
    e.printStackTrace();
}
```

**PreparedStatement Example:**
```java
String query = "SELECT * FROM my_table WHERE name = ?";
try (Connection connection = JDBCConfig.getConnection();
     PreparedStatement preparedStatement = connection.prepareStatement(query)) {
    preparedStatement.setString(1, "Example");
    ResultSet resultSet = preparedStatement.executeQuery();
    while (resultSet.next()) {
        // Process result set
    }
} catch (SQLException e) {
    e.printStackTrace();
}
```

**CallableStatement Example:**
```java
String query = "{CALL my_procedure(?)}";
try (Connection connection = JDBCConfig.getConnection();
     CallableStatement callableStatement = connection.prepareCall(query)) {
    callableStatement.setString(1, "Example");
    ResultSet resultSet = callableStatement.executeQuery();
    while (resultSet.next()) {
        // Process result set
    }
} catch (SQLException e) {
    e.printStackTrace();
}
```


| Feature               | Statement         | PreparedStatement   | CallableStatement        |
|-----------------------|-------------------|----------------------|---------------------------|
| SQL Injection Safe    | ❌                | ✅                   | ✅                        |
| Supports Parameters   | ❌                | ✅                   | ✅                        |
| Caching / Reuse       | ❌                | ✅                   | ✅ (depends on DB)        |
| DB Stored Procedures  | ❌                | ❌                   | ✅                        |
| Usage Simplicity      | ✅ (most basic)   | Medium               | Complex (but powerful)    |

### Transaction Management
Transactions ensure data integrity and consistency. JDBC supports both auto-commit mode and manual transaction management.

**Manual Transaction Management:**
```java
try (Connection connection = JDBCConfig.getConnection()) {
    connection.setAutoCommit(false);
    try (Statement statement = connection.createStatement()) {
        statement.executeUpdate("UPDATE my_table SET name = 'Example' WHERE id = 1");
        connection.commit();
    } catch (SQLException e) {
        connection.rollback();
        e.printStackTrace();
    }
} catch (SQLException e) {
    e.printStackTrace();
}
```

### Advanced Features
- **Batch Processing**: Efficiently process multiple statements in a batch.
- **Scrollable and Updatable ResultSets**: Navigate and update result sets.
- **Blob and Clob Handling**: Store and retrieve large objects.
- **Savepoints**: Define intermediate points within a transaction.
- **Custom Data Types**: Handle custom data types and mappings.

**Batch Processing Example:**
```java
try (Connection connection = JDBCConfig.getConnection();
     PreparedStatement preparedStatement = connection.prepareStatement("INSERT INTO my_table (name) VALUES (?)")) {
    connection.setAutoCommit(false);
    for (int i = 0; i < 1000; i++) {
        preparedStatement.setString(1, "Name " + i);
        preparedStatement.addBatch();
    }
    preparedStatement.executeBatch();
    connection.commit();
} catch (SQLException e) {
    e.printStackTrace();
}
```

### Performance Optimization
- **Connection Pooling**: Use connection pooling to manage database connections efficiently.
- **Batch Updates**: Use batch updates for bulk operations.
- **PreparedStatements**: Reuse `PreparedStatement` to reduce parsing overhead.
- **Indexing**: Ensure proper indexing on database tables.
- **Fetch Size**: Adjust fetch size to optimize data retrieval.

### Best Practices
- **Resource Management**: Always close connections, statements, and result sets.
- **Exception Handling**: Handle SQL exceptions appropriately and provide meaningful error messages.
- **Use of Transactions**: Use transactions to ensure data integrity.
- **Avoid Hardcoding**: Externalize configuration properties.
- **Connection Pooling**: Use connection pools for better performance and resource management.

### Resources
- [JDBC API Documentation](https://docs.oracle.com/javase/8/docs/api/java/sql/package-summary.html)
- [Effective Java](https://www.amazon.com/Effective-Java-Joshua-Bloch/dp/0134685997)
- [Pro JDBC Programming](https://www.amazon.com/Pro-JDBC-Programming-Expert-Books/dp/1590595230)

---

This expert-level wiki page provides an in-depth guide to JDBC, covering advanced concepts, performance optimization techniques, and best practices for enterprise application development.