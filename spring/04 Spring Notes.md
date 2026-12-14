## JDBC 

<img src="images/jdbc.png" width="90%" height="90%">

JDBC provides `Interfaces` that are implemented by `Drivers` that define how to connect with database.  
Different drivers that ensure:   
1. How a connection is established
2. How a query is packaged and how different data types are represented
3. How query results are returned
4. How errors propagate and transactions are handled

### JDBC Interfaces

1. `Connection` Creates active connection between database and java application
   * Manages Transactions, commit and rollback and closes the database connection
2. `Statement` Packages an ordinary sql query and data for sql query is injected, not ideal for user defined input 
3. `PreparedStatement` pakages sql query that allows dynamic input `?` that can be filled later, safe injection.
4. `ResultSet` Stores the result, uses a cursor to navigate the rows, we can use `.next()`, `.getInt("id")` getter methods are available for mapping.  
 
### JDBC Important methods

1. executeQuery() - executes the select statement, returns a resultset
2. executeUpdate() - executes Insert, Update, Delete, returns affected row count
3. execute() - executes both of above, returns weather the result is resultset or not.

### Basic Template for JDBC
```java
public class StudentRepository {

    String url = "jdbc:mysql://localhost:3306/<db_name>";
    String username = "root";
    String password = "...";

    public void createStudent(Student student) {
            String sql = """
                             INSERT INTO students(name, email, age)
                             VALUES(?, ?, ?)
                             """;
            try (
                    Connection connection = DriverManager.getConnection(url, username, password);
    
                    PreparedStatement preparedStatement =
                            connection.prepareStatement(sql);
                ) {
    
                preparedStatement.setString(1, student.getName());
                preparedStatement.setString(2, student.getEmail());
                preparedStatement.setInt(3, student.getAge());
    
                int rowAffected = preparedStatement.executeUpdate();
    
                if(rowAffected == 1) { // returns number of rows affected
                    System.out.println("Create Student successful");
                }
                else {
                    System.out.println("Create Student failed");
                }
            }
            catch(SQLException e) {
                System.out.println("Database connection failed");
                e.printStackTrace();
            }
    
        }
}
```

### PreparedStatement vs Statement
Both wraps sql queries, statement is used for static sql where there is risk of injection, with formatting the same string is obtained after it is resolved (after formatting).

```java
String sql = """
    INSERT INTO students(name, email, age)
    VALUES ('%s', '%s', %d)
    """.formatted(name, email, age);

// This resolves similar to genric string and packaged by statement and sent.
// the underlying SQL Injection problem due to transfer of executable query is still same.
```

Prepared statement packages the query and the data for query both are sent seperately, purpose of prepared statement is to send data and not executable block.

What I ment by Injection is the data in form of `"sql query where name=" + variable_name  + ` we do this type of concatination and the variable that represents data might collide with sql syntax like if something like `or` it is confused with operator  
so prepared statement is used to send both seperately, query and data seperately, this is the purpose.


### Problems in Raw JDBC
These are the functionality that dosent change and scales horizontally, the boiler plate code.
* What need not to be changed:
- Establishing a connection
- Creation of statement
- close connection ans statement.
- Catching SQL Exception

* what needs to be changed:
- SQL Query and its parameter values
- ResultSet mapping

The first part is handled automatically, that leads to spring JDBC from Raw JDBC. The Spring JDBC uses Template Design pattern.
it reduces the complexity of using a system, it wraps around the complex way of using a system into simple way.

<img src="images/template_pattern.png" width="90%" height="90%">

The user need not worry about order of m1, m2, m3, m4 and calling them, the wrapper makes that easy for client to interact, The intent is wrapping the difficiulty of system into simple wrapper.


### DataSource Interface

* The way used by `DriverManager` class is establishing a connection and using it and closing it, is expensive, eg: an application can handle 10K requests but the database cannot have that many active
connections, Spring JDBC uses Connection Pool named HikariCp and Database connections are borrowed from and given back with help of DataSource Interface.   
* The url, username and password are read from `application.properties` application level as connection is not actually established and destroyed repeatedly, it is maintained by a pool. 
* DataSource 

<img src="images/datasource.png" width="90%" height="90%">

The actual implementation of DataSource is provided by Spring and the object is created and managed in IOC container making it a bean. the implementation is `HikariDataSource`

`application.properties` ---> `HikariDataSource (Implementation of DataSource)` ---> `HikariCp connection pool` --> `Borrow and close`. (here its not destroy but give back).

### What spring internally does

1. Detect Spring JDBC and JDBC Driver
2. read spring.datasource.url like properties in application.properties
3. detect and prefer available connection pool implementation, by default prefers `hikaricp`
4. creates configured datasource Implementation i.e mostly the `HikariDataSource` implementation.

### Spring JDBC Template Methods

1. `update()` - Similar to executeUpdate() in JDBC, Create/update/delete
2. `query()`  - Similar to executeQuery() in JDBC, Reading purpose, Select Statement
3. `queryForObject()` - similar to query but only returns one row.

### Code of Spring JDBC and Mapper Interface

```java
    //private StudentRowMapper studentRowMapper = new StudentRowMapper();
    private RowMapper<Student> rowMapper =
            new BeanPropertyRowMapper<>(Student.class); // insted of defining a mapper.

// Query that returns rows affected. update()
public void createStudent(Student student) {
        String sql = """ INSERT INTO students(name, email, age)
                         VALUES(?, ?, ?) """;

        int rowAffected = jdbcTemplate.update(sql,
                student.getName(), student.getEmail(), student.getAge());

        if(rowAffected == 1) System.out.println("Create Student successful");
        else  System.out.println("Create Student failed");
    }

// When Reading someting the format is, `Select`
public Student getStudentById(Long id) {
        String sql = """ SELECT id, name, email, age FROM students WHERE id = ? """;
        return jdbcTemplate.queryForObject(sql,
                rowMapper,
                id);
    }

    public List<Student> getStudent() {
        String sql = """SELECT id, name, email, age FROM students""";
        List<Student> students = jdbcTemplate.query(
                sql, rowMapper);
        return students;
    }

// Row Mapper
public class StudentRowMapper implements RowMapper<Student> {
    @Override
    public Student mapRow(ResultSet rs, int rowNum) throws SQLException {
        Student student = new Student();
        student.setId(rs.getLong("id"));
        student.setName(rs.getString("name"));
        student.setEmail(rs.getString("email"));
        student.setAge(rs.getInt("age"));
        return student;
    }
} 
```

### Hirarchy of important Exceptions 
```
Throwable
└── Exception
    ├── SQLException (Java JDBC) // Some Error
    └── DataAccessException (Spring)
        ├── DataIntegrityViolationException   // violates some constraint (PK, FK, notnull etc)
        |    ├── DuplicateKeyException   // Attempt to insert/update duplicate key. 
        ├── BadSqlGrammarException    // Invalid sql syntax
        ├── EmptyResultDataAccessException   // Nothing Found
        ├── IncorrectResultSizeDataAccessException   // Incorrect result found, say expected a row, got a list etc.
        └── CannotGetJdbcConnectionException   // Unable to obtain a connection 
```
