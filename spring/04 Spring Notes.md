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

### Hibernate Internals 
Important classes:    
- EntityManager
- EntityManagerFactory
- PersistenceContext
- Transactions

* EntityManagerFactory lifespan is entire applictions lifespan, It creates EntityManager object
* @PersistenceContext makes sures that new EntityManager is created for each Transaction
* New PersistenceContext and new EntityManager are created for each transaction

### EntityManager
EntityManager is not merely a class that runs database queries. It is the main JPA interface through which we interact with a persistence context.
<img src="images/entitymanager_working.png" width="70%" height="70%">    
It is created by EntityManagerFactory and its life span is entire application lifespan   
<img src="images/entitymanagerfactory.png" width="70%" height="70%"> 

### Persistence Context
This is like a container, which stores the results which are queried from database, also acts like a cache within same Transaction.    
Main purpose of this is to make the transaction threadsafe, Many threads make changes in PersistenceContext and at the end final changes are reflected in dataBase
to reduce frequent database calls.     
If the entity is not already available in the current persistence context, Hibernate
may:
1. execute a SELECT ,
2. create a Student object from the returned row,
3. place that object in the persistence context,
4. begin managing its state

### Core Advantages of Persistence Context

<img src="images/persistence.png" width="70%" height="70%">  

1. First-level cache: Avoids repeated database queries for the same entity within a transaction.
2. Entity tracking: Keeps track of fetched Java objects (managed entities).
3. Dirty checking: Automatically detects changes to managed entities without requiring explicit update calls.
4. Automatic synchronization: Flushes accumulated changes to the database, generally at the end of @Trasaction func or when commit is explicitly made.
5. Identity guarantee: Fetching the same entity multiple times returns the same Java object instance within the same Persistence Context.
6. In-memory isolation: Each transaction typically has its own Persistence Context, avoiding accidental sharing of managed entity instances between transactions.

step 6 makes it thread safe by the following   
- Each concurrent transaction typically has its own Persistence Context and EntityManager.
- This prevents transactions from sharing the same managed Java entity objects.
- If they shared one Persistence Context, one transaction could see another's uncommitted in-memory changes.
- Per thread one transaction and per Transaction one persistence context and EntityManager and Tracked entities are seperate (This line is just for better understanding)
- if so shared i.e the persistence context, my assumption is valid that resolved results are updated and db cannot figure out how to concurrency control because there is one resolved transaction which is already corrupted by race conditions on java thread level.


### Layer of Hibernate and JPA
Hibernate is standalone with classes of session and SessionFactory and when spring made it official ORM framework new classes like EntityManager and EntitymanagerFactory were extended

<img src="images/hibernate_internal.png" width="70%" height="70%">  

For example of @Transaction internal working in hibernate is, The hibernate code is placed inside a proxy i.e an aspect and pointcut expression can target all the classes with @Transactional
The decorator or proxy pattern like thing      

<img src="images/transactional.png" width="70%" height="70%">  

Lifecycle of EntityManager, whenever EntityManager is created and active after then persistence context is active, it can flush() -> accumulated changes to db without commit or commit() -> flush + commit and when ending of a transaction the entitymanager and persistence context are destroyed.

<img src="images/entitymanager_lifecycle.png" width="50%" height="50%">  

### @PersistenceContext 

This tells spring to insert a EntityManager Proxy into any service bean as Repository beans are singleton (all are by default) we cannot directly insert EntityManager as a bean which is not thread safe.(simply many threads cannot share a single entity manager (i.e many transactions sharing their tracked entities)).

**What Happens when a transaction is initiated**         
when we consider a Transaction, regarding all the service level classes requiring entity manager, A shared proxy is autowired for all service beans. they delegate to entity manager.
as EntityManager is only created whenever a Transaction is initiated, we cannot make it prehand so thats the reason we insert shared proxy insted of inserting entity manager in service beans when we consider a single thread.


when considering many threads, different entitymanager are created for each transactions and seperate persistenceContext so that isolation is achieved in java thread level between transactions.

```text
Singleton Repository
    │
    ▼  Because of @PersistenceContext
Shared EntityManager Proxy
    │
    │ routes the call
    ▼
Transaction-associated EntityManager
    │
    ▼
Persistence Context
```

### Why @Transactional in service, why not in repository
* A repository method often represents one database action. A business operation may involve several repository calls.
* If each repository method had an independent transaction, part of the business operation could commit while a later part failed.
* The service layer is normally the better transaction boundary because it represents the complete business use case.

### Entity Lifecycle
When ever you mark a class with @Entity its life cycle will be in 4 states
- Transient
- Managed
- Detached
- Removed
<img src="images/entitylifecycle.png" width="50%" height="50%">  

* Transient
   ```java
    Student student = new Student();
    student.setName("Rahul");
    student.setEmail("rahul@gmail.com");
  ```
  The Entity Student is created by `new` but not managed by Hibernate i.e not in persistence context, can be tracked by persist() or find(), hibernate will use the same copy when persist() is called
* Managed : after tracked its managed.
* Detached : Hibernate stops managing it, Its row exist in db (delete query is not scheduled)
* removed: Hibernate stops managing it, and delete query is scheduled.Both the cases of detached and removed, changes are not dirty checked. 

**so merge() is like it updates persistence context with the object (Transient,detached state)  and transaction can further update it(reference to persistence context is still there so) and finally db is updated. (assuming update happens at transaction ending)**

### Methods in EntityManager 
* find(): Look up row by ID → load into a Java object → track it (read-only unless you change fields later).
* merge(): Take your existing Java object → find the matching row → overwrite the row's fields with your object's data → return the newly tracked object (while leaving your original input object untracked).
* Persist(): untracked object will be tracked, at the end of transaction an Insert query will be scheduled for execution
* remove(): Tracked object will be untracked, at the end Delete query will be scheduled for execution
* flush(): all the tracked changes are executed (SQL) to the database, commit is not yet made
* refresh(): Tracked Object is updated with what is there in database,  existing changes which are yet to make for the object are discarded.

### Simple Table

| Method | Direction of Data | What Happens to Tracking? | SQL Triggered |
| :--- | :--- | :--- | :--- |
| **`persist()`** | Java Object → DB | Untracked (New) → **Tracked** | `INSERT` (at commit/flush) |
| **`remove()`** | Java Object → DB | Tracked → **Removed** | `DELETE` (at commit/flush) |
| **`flush()`** | Java Memory → DB | Stays **Tracked** | Runs pending SQL **immediately** |
| **`refresh()`** | DB → Java Object | Stays **Tracked** | `SELECT` **immediately** |

### Identity Map Principle
```java
first = entityManager.find(Student.class, 1L);
Student second = entityManager.find(Student.class, 1L)
```
Both point to same object, assuming one persistence context. which ensures there is no conflict of 2 objects representing same row with different data.

### Dirty Checking
In Hibernate, dirty does not mean invalid or corrupted. An entity is dirty when its current managed state differs from the state Hibernate previously knew.
Original state: name = "Rahul"   
Current state: name = "Rohan"   
Update() is scheduled when The state differs. there is no official update() method, this is done by hibernate

### Hibernate is Transactional Write Behind
Write Through approch means each java change -> sql is made immediately. Write behind delays syncronization which saves database bandwidth, unnecessary updates.

### Flush and clear in batch processing
```java
// Regular way which increases persistence context size
for (int i = 0; i < 100_000; i++) {
   Student student = createStudent(i);
   entityManager.persist(student);
}
// Batch processing
for (int i = 0; i < 100_000; i++) {
   Student student = createStudent(i);
   entityManager.persist(student);
     if ((i + 1) % 100 == 0) {
     entityManager.flush();
     entityManager.clear();
     }
}
```

### Common Misconceptions
* “An @Entity object is automatically managed.”
  * No. new Student() is transient until it becomes associated with a persistence
context. 
* “Calling a setter immediately executes an UPDATE .”
  * No. A setter changes the Java object. Hibernate normally detects the change
during flush.
* “Managed means the SQL has already executed.”
  * No. Managed describes the entity’s relationship with the persistence context.
* “ flush() and commit() are the same.”
  * No. Flush executes pending SQL inside the current transaction. Commit completes
the transaction.
* “ detach() deletes the database row.”
  * No. It only stops the current persistence context from managing that object.
* “ merge() makes the same detached object managed.”
  * No. It returns a managed instance containing copied state. The supplied object
remains detached.
* “The first-level cache is shared across the application.”
  * No. It belongs to a single persistence context.
* “A singleton repository shares one physical EntityManager
across all requests.”
  * Normally no. Spring injects a proxy that routes calls to the transaction-associated
EntityManager .


### JPA 

* Unidirectional relation vs Bidirectional Relation  
  * Between Student <-> Department, if student owns department and department has no link to student its Uni, when Student has dept object and department has connection to students then its bidirectional
* Owning side vs Inverse side
  * Who Actually owns is owning side and who dosent is inverse side. (1 is owning and 2 is inverse)
  * ```java
    // Eg 1 
    class Student{
      Long id;
      String name;
      @JoinColumn(name = "dept_id")
      Department dept;
    }
    
    // Eg 2
    class Department{
      Long dept_id;
      String Dept_name;
    }
    // This is Unidirectional and Student is Owning side and Department is inverse side
    ```
  * Nullable relation vs not Nullable
    * When In a relation FK can expect null its nullable and when its not allowed and database row must be assosiated i.e FK mapping must be done, its not nullable.


### Clarification on BiDirectional Relation
assume i have bidirectional relation students and dept, and i use mapping of students -> dept, when i standalone fetch dept and i try to get students, internally i start from students and execute query on them, convert to list and returned as response
```java
@Entity
class Employee {

    @Id
    @GeneratedValue
    private Long id;

    @ManyToOne
    @JoinColumn(name = "department_id")
    private Department department;
}

@Entity
class Department {

    @Id
    @GeneratedValue
    private Long id;

    private String name;

    @OneToMany(mappedBy = "department")
    private List<Employee> employees = new ArrayList<>();
}
// This mapped by tells to reuse the mapping of deparment even when standalonely I ask about employees list. 
```

### BiDirectional Relation  
- Inserts and Deletes are read-only from inverse side.even if i store them in persistence context, only from side of @JoinColumn i can actually insert into table in all the cardinality or In ManyToMany insertion into new table.  


### JPA FAQs
* Why should we even mention cardinality mapping, (@OneToMany..) ?
  * the pupose of we specifiying cardinality in annotation as this dosenot even help in query , the reason is That ORM here understands the relation , what to expect in result, when we try to fetch an id that is inside another fk related table it does it and we stay in abstraction.
  * FK mapping: Understands which side owns the relationship and where the FK/junction table is.
  * Query generation: Knows how to retrieve associated entities when navigating relationships.
* Explain why we can store class's object in Hibernate/JPA and why not in JDBC
  * in JDBC we understand/handle the relation(i.e what to expect as a result),Foreign Key mapping(manual),Query writing (manual joins). in Hibernate it automatically understands the relation (what to expect by cardinality annotations), FK mapping by other entities primary key, when queried it can generate joins automatically.
* @ManyToOne( optional = false) vs @JoinColumn(nullable = false)
  * @ManyToOne(optional = false) → JPA relationship rule: an Employee must have a Department. The association cannot be null. used by ORM to understand relationship
  * @JoinColumn(nullable = false) → Database column rule: department_id should have a NOT NULL constraint, uses this to create db schema, db level.


### @MapsId
- When There is Child and Parent Relation
```java
@Entity
class Profile {
   @Id
   private Long id; 
   
   private String bio;
   @OneToOne
   @MapsId
   @JoinColumn(name = "id")
   private User user;
}
// who ever is created first is Parent so parent is `user` and User PK is Used as PK of Profile
// so seperate tables are created and Fk id and and PK i.e (@Id i.e profile id) are exactly same values
```
This is helpful when Child i.e profile cannot exist without User.

- Catch : When you insert data from postman and Fill the Id field which is auto-generated, Spring assumes its Detached insted of Transient as the field which upon null tells that its Transient and not null it assumes There might exist a row. (spring is smart enough). 

### Doubts 

* @MapsId Almost correct. But you still declare the id field in UserProfile.
  * ```java 
    @Id
    Long id;
    
    @OneToOne
    @MapsId
    User user;
    ```
    Here id is used of user but field is necessary even its taken from user. @MapsId tells Hibernate to use User's PK as UserProfile's PK. You don't generate a separate ID.
* Why should i update both the sides, say in OneToMany one side is Owning side and one is Inverse side, as the List is populated on time of requirement, query is executed and resulting rows are converted into List<students> then why updating them ?
  * ```java
      @Entity
      class Department {
          @OneToMany(mappedBy = "department", cascade = CascadeType.ALL)
          List<Student> students;
      }
      
      @Entity
      class Student {
          @ManyToOne
          @JoinColumn(name = "department_id")
          Department department;
      } 
    ``` 
    Here i need not to update students list upon new student adding just updating the owning side is enough for persistence, to maintain in-memory consistency we do update both create student and update department and in List of students in department we add the new student, This is for in memory consistency.   


### Cascade

Assuming in Many cases there lies a relationship like department-student where department should contain students and without students there lies no meaning in department and This is one of the reason why cascade helps, when i add a new department all the students in the list which the new department contains should also be added.

```java
@Entity
public class Department {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @OneToMany(
            mappedBy = "department"
            cascade = CascadeType.ALL
    )
    private List<Student> students = new ArrayList<>();
}
```

* when i delete department all the related students to also be deleted
* The another problem is FK constraint, i.e students table depends on department table and you cannot directly delete department because the FK values in students would be inconsistent data then so students should be deleted first then the department, lot of manual work, thats what cascade helps in.

### Fetch Types

* @OneToOne	FetchType.EAGER
* @ManyToOne	FetchType.EAGER
* @OneToMany	FetchType.LAZY
* @ManyToMany	FetchType.LAZY
* @ElementCollection	FetchType.LAZY

"ToOne" Defaults to Eager and Rest are Lazy.

When The Fetch Type is Eager, All the entities which are reachble if we assume them like a graph, the all are loaded which Makes Database slow. Insted a proxy is inserted which internally creates the demand thus loading it on demand.

Eg: If Students internally contain Department, Profile, Activities and internally department contain faculty, staff and Activities Further contain some other entities this is a huge Reachable graph. On Eager We load everything which is not usful so lazy Strategy allows to insert a proxy which is like a dummy thing and when we actually request it the required entity is loaded on demand, This is the work done by proxy.

### N + 1 Problem

Using Lazy is Good.The N+1 problem is when you Fetch some List of Entities (1) Root Query and as Every entity in list is lazy and if we need some other entity like student <-> department, each entity fires a db call for department which leads to N queries.

The effect of this problem is reduced by Persistence context (First level Cache) if we assume same example, There lies ManyToOne relation among students and department. When We are looping through N Students and Assuming there exists 3 departments total and once they are stored in persistence context assuming only 3 calls that reach actual database, rest of all the calls get directly from the Persistence context, this reduces The effect but the underlying problem is the same.    


as changing back to eager is global operation, We prefer Eager stragegy only where ever N+1 problem or related problem is caused and rest other places we prefer Lazy. Where One Eager Query i.e Mostly using some Joins Query is better than N queries.


To achieve We use The FetchType as Lazy and use @EntityGraph
```java
@EntityGraph(attribuitePaths = {"department", "profile"})
public void printDepartments(List<Students> students){

  for(Student s : students){
    print(s.getDepartment())
  }
}
```

### What does @EntityGraph does for Nested Relations

defaultly, The Recursively nested are not Fetched by Eager even if Eager is mentioned in EntityGraph, eager works for the first level.

We can specify which nested fields to load eagerly inside the Eagerly fetched entity. 
```java
@EntityGraph(attributePaths = {"department.manager"})
List<Student> findAll();

Student
├── id, name, age           → Loaded
├── department              → Loaded
│   ├── id, name            → Normally loaded as entity fields
│   ├── manager             → Loaded
│   ├── employees           → LAZY
│   └── location            → LAZY
└── other relationships     → LAZY
```
Think of how hard will it be if we were in JDBC or spring JDBC level ? To make application this faster, To achive Lazy Loading how many sql Queries would be required and How easily an application can be tightly coupled of sql queries. 

* Tight coupling: Application heavily depends on it, and changing or removing it can break the application.

