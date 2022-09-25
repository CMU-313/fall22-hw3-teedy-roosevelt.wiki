# Background

The Java backend of this codebase contains many utilities for querying/updating an internal database. ACLs, Users, Documents, etc. each have their own table as well as tools for interfacing with this table. These tools are what REST APIs in the middleware use to communicate with the database. This article will attempt to explain the procedure for creating a new table along with the interface for it.

NOTE: this page is a work in progress. Multiple topics are still missing, some of them possibly quite important.

# Existing example

## Table example

Below is an exerpt of the coed from the file that defines the table that stores users (from `User.js`):

```java
@Entity
@Table(name = "T_USER")
public class User implements Loggable {

    @Id
    @Column(name = "USE_ID_C", length = 36)
    private String id;
    
    @Column(name = "USE_IDROLE_C", nullable = false, length = 36)
    private String roleId;
    
    @Column(name = "USE_USERNAME_C", nullable = false, length = 50)
    private String username;
    
    @Column(name = "USE_PASSWORD_C", nullable = false, length = 100)
    private String password;

    ... // Repeated for other attributes

    public String getId() {
        return id;
    }

    public User setId(String id) {
        this.id = id;
        return this;
    }

    public String getRoleId() {
        return roleId;
    }

    public User setRoleId(String roleId) {
        this.roleId = roleId;
        return this;
    }

    ... // Repeated for the other attributes

    @Override
    public String toString() {
        return MoreObjects.toStringHelper(this)
                .add("id", id)
                .add("username", username)
                .add("email", email)
                .toString();
    }

    @Override
    public String toMessage() {
        return username;
    }
}
```

We see that the class is defined with two decorators on top of it `@Entity` and `@Table(name = "T_USER")`. The latter controls the name of the table when we are doing SQL queries. The class itself implements the `Loggable` interface. It has one private field per column of the table, each tagged with an `@COLUMN` decorator that specifies how that field translates to a column of a SQL table. One of them is also tagged with the `@ID` decorator, indicating which column is the primary key of the table. Afterwards, each of these fields has a getter and setter method. Also, for compatability with debugging utilities and other communication protocols, there is a `toString` method and `toMessage` method.

## DAO example

To query/update this table, we use a Data-Access-Object (DAO) class in `UserDao.java`. This class contains all of the methods that interface with the table itself. Any APIs that insert, update, retrieve, or delete rows from the table must invoke methods from this class to do so. The `UserDao` class has the following methods:
* Input a username & password and authenticate them
* Add a new user to the database
* Replace a user
* Update a user's storage quota
* Update a user's password
* Update a user's hashed password
* Update a user's onboarding status
* Find the user with a certain ID
* Find the user with a certain username
* Remove a user from the database
* Hash a user's password
* Find all user's that meat a certain criteria
* Sum the total storage used by all active storage
* Count how many users are active

We can look at 3 of these to observe examples of how to interact with the SQL API provided for database operations.

1. Getting the current total storage of all active users:

```java
public long getGlobalStorageCurrent() {
   EntityManager em = ThreadLocalContext.get().getEntityManager();
   Query query = em.createNativeQuery("select sum(u.USE_STORAGECURRENT_N) from T_USER u where u.USE_DELETEDATE_D is null");
   return ((Number) query.getSingleResult()).longValue();
}
```

We see the call to `ThreadLocalContext.get().getEntityManager()` which provides us with an object `em`. We can use this object to make a normal SQL query, using the column/table names from `User.java` (which is imported into this file). Afterwards, the `.getSingleResult()` method is used to extract the output of the query.

To get multiple results instead of a single result, we would use `.getResultList()` instead of `.getSingleResult()`.

2. Updating a User's quota:

```java
public void updateQuota(User user) {
   EntityManager em = ThreadLocalContext.get().getEntityManager();
        
   // Get the user
   Query q = em.createQuery("select u from User u where u.id = :id and u.deleteDate is null");
   q.setParameter("id", user.getId());
   User userDb = (User) q.getSingleResult();

   // Update the user
   userDb.setStorageCurrent(user.getStorageCurrent());
}
```

In this example we see that things start out the same way, except that the query has a parametrized value `:id` which is set by calling `q.setParameter`. This allows us to customize our queries based on the input arguments. The value we receive from the query (`userDb`) is the User object currently stored in the database. The argument the function received (`user`) is the new value witht he updated quota. We propagate the change to the database by extracting the storage quota from the user object with the getter method on the new value, then using the setter method on the old one.


3. Creating a new user:

```java
public String create(User user, String userId) throws Exception {
   // Create the user UUID
   user.setId(UUID.randomUUID().toString());
        
   // Checks for user unicity
   EntityManager em = ThreadLocalContext.get().getEntityManager();
   Query q = em.createQuery("select u from User u where u.username = :username and u.deleteDate is null");
   q.setParameter("username", user.getUsername());
   List<?> l = q.getResultList();
   if (l.size() > 0) {
      throw new Exception("AlreadyExistingUsername");
   }
        
   // Create the user
   user.setCreateDate(new Date());
   user.setPassword(hashPassword(user.getPassword()));
   user.setPrivateKey(EncryptionUtil.generatePrivateKey());
   user.setStorageCurrent(0L);
   em.persist(user);
        
   // Create audit log
   AuditLogUtil.create(user, AuditLogType.CREATE, userId);
        
   return user.getId();
    }
```

First a new UUID is used to generate the primary key for this new table entry (since these need to be unique). Then, a query is used to look for anyone with the same username already in the table (if so, we throw an error). Afterwards, several of the attributes of the User object provided are altered, then the object is stored in the databae by calling `em.persist(user)`.

# Steps to add a new backend data store

In this example, we will use the same Book data store that was previously alluded to in the wiki page on creating a new middleware REST API. In particular the BookDao will need at least the following:
* A method `create(title, author_name, page_count, isbn)` that adds a new Book to the database.
* A method `getBookWithTitle(title)` that returns the Book object with a certain title (or null if not found).

## Creating the new table

We start by creating the file `Book.java` as follows:

```java
package com.sismics.docs.core.model.jpa;
import javax.persistence.Column;
import javax.persistence.Entity;
import javax.persistence.Id;
import javax.persistence.Table;

import com.google.common.base.MoreObjects;

@Entity
@Table(name = "T_BOOK")
public class Book implements Loggable {
    @Id
    @Column(name = "BOOK_TITLE", nullable = false, length = 100)
    private String title;

    @Column(name = "BOOK_AUTHOR_NAME", nullable = false, length = 100)
    private String author_name;

    @Column(name = "BOOK_PAGE_COUNT", nullable = false)
    private Integer page_count;

    @Column(name = "BOOK_ISBN", nullable = false)
    private Integer isbn;

    public String getTitle() {
        return title;
    }

    public String setTitle() {
        return title;
    }

    public String getAuthorName() {
        return author_name;
    }

    public Book setAuthorName(String author_name) {
        this.author_name = author_name;
        return this;
    }

    ... // Getters & setters for the other fields

    @Override
    public String toString() {
        return MoreObjects.toStringHelper(this)
                .add("title", title)
                .add("author_name", author_name)
                .add("page_count", page_count)
                .add("isbn", isbn)
                .toString();
    }

    @Override
    public String toMessage() {
        return title;
    }
```

## Creating the new DAO

Next we create the file `BookDao.java` to implement the methods we required above:

```java
package com.sismics.docs.core.dao;
import com.sismics.docs.core.model.jpa.Book;
import javax.persistence.EntityManager;
import javax.persistence.NoResultException;
... // Other imports

public class BookDao {
   public void create(String title, String author_name, Integer page_count, Integer isbn) {
      Book book = new Book();
      book.setTitle(title);
      book.setAuthorName(author_name);
      book.setPageCount(page_count);
      book.setIsbn(isbn);
      em.persist(book);
      AuditLogUtil.create(book, AuditLogType.CREATE, title);
   }

   public Book getBookWithTitle(String title){
      EntityManager em = ThreadLocalContext.get().getEntityManager();
        try {
            Query q = em.createQuery("select b from Book b where b.title = :title");
            q.setParameter("title", title);
            return (User) q.getSingleResult();
        } catch (NoResultException e) {
            return null;
        }
   }
}
```