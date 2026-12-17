## JDBC 

<img src="images/jdbc.png" width="70%" height="70%">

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


## Spring JDBC

jdbcTemplate class is like a template pattern over raw jdbc and provides query, queryForObject and update similar to raw JDBC. for previous methods like execute, executeQuery and executeUpdate.    

<img src="images/template_pattern.png" width="70%" height="70%">

The user need not worry about order of m1, m2, m3, m4 and calling them, the wrapper makes that easy for client to interact, The intent is wrapping the difficiulty of system into simple wrapper.


### Usage of DataSource Interface by Spring JDBC

Spring JDBC uses implementation of Datasource interface i.e HikariDataSource through that it can borrow the connections from the connection pool. 

### DataSource Interface

* The way used by `DriverManager` class is establishing a connection and using it and closing it, is expensive, eg: an application can handle 10K requests but the database cannot have that many active
connections, Spring JDBC uses Connection Pool named HikariCp and Database connections are borrowed from and given back with help of DataSource Interface.   
* The url, username and password are read from `application.properties` application level as connection is not actually established and destroyed repeatedly, it is maintained by a pool. 

<img src="images/datasource.png" width="70%" height="70%">

The actual implementation of DataSource is provided by Spring and the object is created and managed in IOC container making it a bean. the implementation is `HikariDataSource`

`application.properties` ---> `HikariDataSource (Implementation of DataSource)` ---> `HikariCp connection pool` --> `Borrow and close`. (here its not destroy but give back).

### What spring internally does

1. Detect Spring JDBC and JDBC Driver
2. read spring.datasource.url like properties in application.properties
3. detect and prefer available connection pool implementation, by default prefers `hikaricp`
4. creates configured datasource Implementation i.e mostly the `HikariDataSource` implementation.

### Spring JDBC Template Methods

1. `update()` - Similar to `executeUpdate()` in JDBC, Create/update/delete, returns `int` rows affected count
2. `query()`  - Similar to `executeQuery()` in JDBC, Reading purpose, Select Statement, returns `List<T>` commonly.
3. `queryForObject()` - similar to `query()` but it expects one row and only returns one row.

### Code of Spring JDBC and Mapper Interface

```java
  @Repository
public class StudentDao {

    private final JdbcTemplate jdbcTemplate;

    // Automatic mapping: DB columns → Student properties
    private final RowMapper<Student> rowMapper =
            new BeanPropertyRowMapper<>(Student.class);

    public StudentDao(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }

    // INSERT
    public void createStudent(Student student) {
        String sql = "INSERT INTO students(name, email, age) VALUES(?, ?, ?)";

        int rows = jdbcTemplate.update(sql,
                student.getName(), student.getEmail(), student.getAge());

        System.out.println(rows == 1 ? "Success" : "Failed");
    }

    // SELECT one row
    public Student getStudentById(Long id) {
        String sql = "SELECT id, name, email, age FROM students WHERE id = ?";
        return jdbcTemplate.queryForObject(sql, rowMapper, id);
    }

    // SELECT multiple rows
    public List<Student> getStudents() {
        String sql = "SELECT id, name, email, age FROM students";
        return jdbcTemplate.query(sql, rowMapper);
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


###  Hibernate

* Flow of Hibernate is: `EntityManager` (JPA Interface implemented by Hibernate) -> `Raw JDBC` -> ... -> `DB` 
* More higher level of abstraction, Here we get EntityManager class, gives some methods like 
  - find(), persist() (similar to save), remove() etc.
*  Here in Hibernate as this is an ORM, it generates queries and maps the Java Object to DB rows, (Object to relation mapping)    
* Tight coupling on SQL queries and Reducing The manual transition of Mapping from object to Relation, (i.e What ORM does)

### Responsibilities of ORM
* Mapping MetaData
* SQL Generation and Parameter Binding (i.e filling up of `?` in sql query)
* Mapping of result set, and overall Relationship management (The foriegn Keys etc)

### JPA Jakarta Persisitence API Contract
* EntityManager
* Entity
* Id
* EntityManagerFactory
* PersistenceContext

The real implementation is provided by Hibernate, i.e it fulfills the contract of JPA i.e its ideology, rules etc and its also an ORM.    

**Schema Generation** we use `spring.jpa.hibernate.ddl-auto=` and we have 
- create: Creates the schema every time the application starts and drops the old schema.
- update: Creation is done once and further updates are performed
- validate: validate The entities (Java) with the database schema. (No creation and no insertion)
- create-drop: similar to create but when app closes it drops the schema, unlike create which drops when app restarts not upon closing.

### @PersistenceContext upon Entity manager 
```java
@Repository
  public class StudentPersistenceRepository {
   @PersistenceContext
   private EntityManager entityManager;

   public void persist(Student student) {
     entityManager.persist(student);
   }
   public Student findById(Long id) {
     return entityManager.find(Student.class, id);
   }
   public void remove(Student student) {
     entityManager.remove(student);
   }
}
```
Here this `PersistenceContext` annotation is used for Indication for spring
* That annotation insted of injecting the EntityManager to all the threads which can cause race condition, it injects a proxy to repository and all threads that interact through proxy and it delegates to  EntityManager and it decides what the final query should be, insted of updating there itself in each thread and causing race condition !
* so that it uses proxies to intercept for methods persist(), find() etc. and Thread-safety as above.

### Annotations in JPA - Hibernate

* @Transient - Fields that are not included in Object to DB mapping 
* @Enumrated(EnumType.String) - For Enum we place this
* @Convert(BooleanToYesNoConverter.class)

* @Column( 
 name = "student_name",    
 nullable = false,     
 unique = false,     
 length = 100,    
 insertable = true,    
 updatable = true       
)          
For Fields we have Column annotation this contains metadata.

## Storing of Unrelated fields 
@Embedded 
@Embeddable

Instead of unrealted fields we place them this way:
```java
@Entity
@Table(name = "students")
public class Student {
   @Id
   @GeneratedValue(strategy = GenerationType.IDENTITY)
   private Long id;
   private String name;

   @Embedded
   private Address address;
}

@Embeddable
public class Address {
   @Column(name = "address_line")
   private String addressLine;
   private String city;
   private String state;
   @Column(name = "postal_code")
   private String postalCode;
}
```

### How An Element Collection should be stored 

this makes a seperate table:
```java
@ElementCollection // Tells This Collection should be converted to a table
@CollectionTable( // Takes MetaData of the table created
 name = "student_skills",  // Name of Table
 joinColumns = @JoinColumn(name = "student_id") // to The Entity where it belongs i.e inside,
                                                // The FK -> PK relation is made automatically,
                                                // We just give name to FK row 
)
@Column(name = "skill") // Column of new row made 
private Set<String> skills = new HashSet<>();
```
