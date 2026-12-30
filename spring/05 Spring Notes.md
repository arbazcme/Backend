## Types of Proxies in Spring / Hibernate

A **Proxy** is an intermediary object that controls access to an actual object and can perform additional operations before or during delegation.

### 1. Hibernate Lazy Loading Proxy

**Purpose:** Delays fetching entity data until it is actually needed.

- When an entity has a `LAZY` relationship, Hibernate can provide a proxy instead of immediately fetching the associated entity.
- The proxy initially holds the entity's identifier.
- When a method requiring the actual entity data is invoked, the proxy intercepts the call.
- Hibernate executes a database query and initializes the proxy with the actual entity state.
- Subsequent accesses use the initialized entity.

**Example:** Accessing `student.getDepartment().getName()` triggers fetching of Department if it hasn't been initialized.
```java
class Student {
  Long id;
  Department department; // proxy is inserted 
  Profile profile; // proxy is inserted here
}
```
### 2. Spring AOP Proxy

**Purpose:** Adds additional behaviour around method execution without modifying the actual class.

- Spring creates a proxy around the actual Spring bean.
- When a method is called through the proxy, it intercepts the invocation.
- Executes applicable advice (Before, After, Around, etc.).
- Delegates execution to the actual target object.
- Additional advice can execute after the target method returns.

**Examples:** `@Transactional`, `@Cacheable`, method-level security, logging.

**Flow:** Client → AOP Proxy → Advice/Interceptor → Actual Bean → Return.

### 3. Spring @Lazy Bean Proxy

**Purpose:** Delays creation of a Spring-managed bean until it is first needed.

- When a bean is marked with `@Lazy`, Spring can create a proxy.
- The proxy acts as a placeholder (can be placed in place of the actual bean).
- The main usecase is when Eager bean Needs a Lazy bean as dependency, we insert a proxy there until it actually needs it.
**Example:**
```java
@Component
@Lazy
class PaymentService {
    public void pay() {}
}
```

## Spring Data vs Spring Data JPA 

Spring Data is like an umbrella term, That provides Interface that should be extended (not implemented) for persistence logic (any logic that deals with db).   
For any data model (SQL, NOSQL etc) This provides interface.  

For SQL and NoSQl its Like  
<img src="images/spring_data_and_jpa.png" height="60%" width="60%">    

Spring data is like a contract/interface that defines common Concepts Like paging, sorting, persistence, finding that is present in all the types database models,
and when I need to proceed in sql direction, Spring JPA introduces contract/interface that are sql related (JpaRepository, JPQL, @EntityGraph),
and Hibernate provides internal implementation.   
```text
So its Like Spring Data -> Spring JPA -> JPA (All of these are contracts)
```
### Contracts at each level
- Spring Data: Common repository abstractions like CRUD, paging, sorting and repository patterns.
- Spring Data JPA: Adds JPA-specific abstractions like JpaRepository, EntityGraph support, etc.
- JPA: Defines the ORM specification and contracts like EntityManager, PersistenceContext, @Entity, JPQL.

## Spring JPA 

Spring JPA is what provides abstraction over JPA

The JPA code looks like 
```java

class StudentRepository{

    @PersistenceContext
    public EntityManager entitymanager;

    public void save(Student student){
        entityManager.persist(student);
    }
    public void findById(Long id){
      return entityManager.find(Student.class, id);
    }
}
```
When we look at code like this, for almost all the Repository layer its the same, The <EntityClass, PrimaryKey> is what changing and rest of all methods are same. so what spring JPA
does is, provide abstraction further

```java
public interface StudentRepository extends JpaRepository<Student, Long>{}
```
This what you need, basic starter CRUD functions are already present (findById, findAll, deleteById..)  

So overall this will be High Level View from the service perspective   
<img src="images/repository_layer_.png" height="60%" width="60%">   
Hibernate provides implementation for the methods of extended Repository (i.e here JpaRepository)

### Common Problem in Both Directions  
<img src="images/common_problems_in.png" height="60%" width="60%">   
Even If I consider the path of spring JDBC or Spring JPA both has common problem of `Repository Boilerplatecode` That is solves by Spring Data JPA.


## Hirarchy of Repositories In Spring JPA
<img src="images/hirarchy_in_repository.png" height="60%" width="60%">   

- `Repository` 	Marker interface, acts as a base for abstraction.
- `CrudRepository`	Basic CRUD operations. Returns Iterable for collection results.
- `ListCrudRepository`	Same CRUD functionality, but collection-returning methods use List instead of Iterable.
- `PagingAndSortingRepository`	Adds pagination and sorting capabilities, Sort still uses Iteratable.
- `ListPagingAndSortingRepository` sorting with List-based collection results.
- `JpaRepository`	Adds JPA-specific functionality such as flushing, batch operations and JPA integration.

### Why Move To List from Iteratable
- Iteratable -> collection -> List
- List Provides Indexed access, Direct size() and other List based method (indexOf, contains, lastIndexOf) and Direct Streams access, to reduce the overhead of conversion each time.


## Spring JPA Responsibilities
* Providing common crud operations
* Providing Repository Implementation code (JPA code Abstraction via SimpleJpaRepository)
* Deriving Queries from Method names (Query Generation Infrastructure, code which deals with how to convert)
* Executing custom queries   

<img src="images/working_of_repository.png" height="60%" width="60%">   

* StudentRepository proxy is created from StudentRepository Interface, that decides weather its a common function (findById etc which are from ParentInterfaces like CrudRepository.. etc) if so it uses SimpleJpaRepository which has code for common functions defined
* As we know above EntityName and Primary key are enough for any standred methods SimpleJpaRepository has already predefined JPA code that uses entityManager
* if its not a common function and query has to be generated from Function name it passes it to Query generation Infrastructure of spring JPA that generates JPQL query
* If custom query (JPQL/SQL) is given the query generation step is skipped (JPQL -> SQl is done by hibernate)
* The Control reaches to hibernate after any of these steps
In simple Spring JPA has access to Query Generation infrastructure which generates JPQL, Generation of SQL from JPQL is part of Hibernate's Task.

### How SimpleJpaRepositry looks like
<img src="images/simpleJpaRepository.png" height="60%" width="60%">   

### How does SaveAll() work

In Spring it does it simply calls save(), N times. This makes repeated interactions with persistence context and (It happens batch wise). The Persistence context is resonsible for generating the query. (The optimization happens over there)

### More on Function name to query generation 
<img src="images/query_generation_from_fn.png" height="60%" width="60%">   

In complex sitiations where manual JPQL query makes more sense than very complicated function name then we can use @Query() and @param() inside the parameter list of the function inside repository
```java
@Query("Select s from Student s
      where s.id = :id
")
Optional<Student> getStudentById(@Param("id") Long id);
```

### Way of writing JPQL queries for Joins
* The reason from sql -> JPQl is we should have an understanding of db schema if we need to write sql, the dependency is removed and jpql depends on entitiy fields.
* Explicit way
  * ```jpql
    select s from Students s
    Join s.Department d
    where d.active = true
    ```
* Implicit way
  * ```jpql
    select s from Students s
    where s.department.active = true
    ```
  As we are storing object reference that tells Hibernate to create FK relation, same we use for making simpler joins.

### Sort and Pagination

pagination is used to take data in chunks format to avoild huge data queries.
```java
Pageable pageable = PageRequest.of( pageNumber , pageSize, Sort )
StudentRepository.findAll(pageable)

Sort sort = Sort.of(EntityField).ascending();
```


### Internal detail Page vs Slice
<img src="images/page_vs_slice.png" height="60%" width="60%">   

Page and slice are same but the difference is 
Page has `getTotalElements()` and `getTotalPages()` and slice dosent.

This internally require to execute one extra sql count query and if your application doesnt require these methods better to switch to Slice. 


## Transactions

@Transactional is annotation used for Transaction and The entire code inside this is treated as a single unit, commits or rollback happens
 This is hibernate code that interacts with persistence context, but the code behind @Transactional is also similar to this.
```java 
Session session = sessionFactory.openSession();
Transaction tx = session.beginTransaction();

try {
    session.persist(student);
    tx.commit();
} catch (Exception e) {
    tx.rollback();
    throw e;
} finally {
    session.close();
}
```
Purpose of this is Spring AOP uses Proxy like pattern and uses @Around advice for intercepting, These Interceptors and AOP's help in this way. 

### The True difference between Interceptor and AOP's
* Aop's are better suited at Method level, where we have entire control over targert, what should happen before, afterThrowing,afterReturning and after. This is better suited at Methods which are related to business logic like eg @Transactional
* Interceptors are at different level, there revolve around Request, Assuming HTTP
  * They have direct access to HttpRequestServlet and HttpResponseServlet (Req and res objects)
  * They can control weather request should be allowed further or not.
  * Path based matching like `addPathPatterns, excludePathPatterns` which are related to request not Methods.

### Checked vs Unchecked Exceptions
The default Transaction Rollbacks whenever there is a runtime exception, Not for checked exceptions. To explicitly specify   
`@Transactional(rollbackFor = { SQLException.class, IOException.class })`


### Transaction's Isolation Levels

* Required - This is between the how the inner methods inside a Transaction depend on outer, Order - payment.
   * ```java
       @Transactional
       public void placeOrder(Order order, Payment payment){
         orderRepository.save(order);
         paymentRepository.validatePayment(payment);
       }
      ```
  * So based on the inner methods Required tells to use the same existing transaction created by `placeOrder` insted of creating new.(this implies sharing same entityManager and persistence context). if there is no parent transaction it creates a new transaction.
  * using `@Transactional(propagation = Propagation.REQUIRED)` Upon Rollback of inner methods The outer transaction also rollbacks.(This is default)
* Requires_new - Unlike Required which uses the Transaction of parent when available or creates new, this creates new Transaction in both scenarios.
  * What happens to previous transaction when new transaction is there, the previous parent transaction is suspended/paused until this current new transaction finishes (the parent transaction doesnot commit or rollback)
  * This `Suspened` helps a lot in visualization
  * ```java
      @Transactional
       public void placeOrder(Order order, Payment payment){
         orderRepository.save(order);
         paymentRepository.validatePayment(payment); // assuming commits
         Throw new RuntimeException("");
       }
  
        // Inside payment
        @Transactional(propagation = Propagation.REQUIRES_NEW)
        public void validatePayment(Payment payment){
          // Some operation that commits/rollbacks
        }
    ```
    * Here ValidatePayment succeds even when PlaceOrder Transaction fails, why? the parent transaction is suspended and new transaction is created and it commits, later the parent transaction is resumed.

<img src="images/requires_new.png" height="60%" width="60%">   

* Supports - If parent has a transaction, use the transaction and if not proceed without creating a transaction.
   * Use case is for helper methods, It works well with parent methods, if there is a transaction it supports, and if there is not, even then proceeds without creating one.
* Manditory - If parent has a transaction, use the transaction and if not Throw an exception.
* Not_Supported - If parent has Transaction then suspend it and execute the method witout transaction.
* Never - More strict than Not_supported, Throws exception when parent with exception calls it.
* Nested - if There is a parent transaction is present it uses it, if not creates new (Same as Required) but it creates a savepoint in db (Roll back will only undo till the previous savepoint in a transaction)

The savepoint is exactly where parent txn ends and child txn begins. 
```text
BEGIN (Parent Transaction)

    op1
    op2

    SAVEPOINT S1  <-- Parent's work ends here;
                      Nested scope starts here.
        op3
        op4
    ROLLBACK TO S1

    Parent continues...
    op5
COMMIT
```

## Isolation levels
This comes into picture when concurrency is involved.

* The Problems (Biggest/ Worst to Smaller)
  * Dirty Read - (T2 reading the uncommited changes of T1)
    * Problem : creates Inconsistency in database, Transaction reading uncommited values and gets commited.
  * Non-repeatable read - (When ever we query for a row, we find a new value in it )
     * Problem : When you are dealing with one row, and reached some conclusion i.e say about to withdraw everything, other Txn removes all and commits, as the value changed now This Txn is in inconsistent state, sometimes database can stop due to negative balance here, but there is a possibility of this.
  * Phantom Read - ( When ever we query for some number of rows, the count of rows change each time)
     * Problem : This is a case which deals with count of rows, Assuming some business logic where i want to reduce/add salary to employess if row count becomes x, and when I am about to, other Txn adds or removes rows, this causes prev Txn to be in inconsistent state.
     * Because of this problem is occured in some specific cases only, and in many cases we can use this `REPEATABLE_READ` as this is rare business requirement.
  * Seralizable : One implementation is locking of rows which one transaction deals with, The expected result is same as if Txn are serializable, althrough internally some concurrency might be achieved (when Txn are not related they can concurrently execute).

The Isolation levels
```text
Isolation.READ_UNCOMMITTED - Dirty read (allowed), Non-repeatable read (allowed), Phantom read (allowed)
Isolation.READ_COMMITTED   - Dirty read (Not allowed), Non-repeatable read (allowed), Phantom read (allowed)
Isolation.REPEATABLE_READ  - Dirty read (Not allowed), Non-repeatable read (Not allowed), Phantom read (allowed)
Isolation.SERIALIZABLE     - Dirty read (Not allowed), Non-repeatable read (Not allowed), Phantom read (Not allowed)
```
Althrough some times database schema avoids the problem even when isolation levels allow it, But still there is a chance of inconsistent entry entering into db, when incorrect isolation level is chosed.

*  when the data fetched and another txn changing affects current txn then this is  `Non-repeatable read problem`, when the change of data dosent matters, we can use just `READ_COMMITED` (Just an example where read commited can be used).

