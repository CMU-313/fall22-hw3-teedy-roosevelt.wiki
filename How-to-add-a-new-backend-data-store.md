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

There is also SQL code in the codebase that sets up the database structure itself. There are a number of files of the form `dbupdate-XXX-0.sql` which define each table's schema, define connections between tables, insert pre-loaded values, etc. Below is a subset of some of the SQL code in several of these files which pertains to the User table:

```sql
create memory table T_USER ( USE_ID_C varchar(36) not null, USE_IDLOCALE_C varchar(10) not null, USE_IDROLE_C varchar(36) not null, USE_USERNAME_C varchar(50) not null, USE_PASSWORD_C varchar(60) not null, USE_EMAIL_C varchar(100) not null, USE_THEME_C varchar(100) not null, USE_FIRSTCONNECTION_B bit not null, USE_CREATEDATE_D datetime not null, USE_DELETEDATE_D datetime, USE_PRIVATEKEY_C varchar(100) default '' not null, primary key (USE_ID_C) );

alter table T_AUTHENTICATION_TOKEN add constraint FK_AUT_IDUSER_C foreign key (AUT_IDUSER_C) references T_USER (USE_ID_C) on delete restrict on update restrict;
alter table T_DOCUMENT add constraint FK_DOC_IDUSER_C foreign key (DOC_IDUSER_C) references T_USER (USE_ID_C) on delete restrict on update restrict;
alter table T_FILE add constraint FK_FIL_IDUSER_C foreign key (FIL_IDUSER_C) references T_USER (USE_ID_C) on delete restrict on update restrict;
alter table T_USER add constraint FK_USE_IDLOCALE_C foreign key (USE_IDLOCALE_C) references T_LOCALE (LOC_ID_C) on delete restrict on update restrict;
alter table T_USER add constraint FK_USE_IDROLE_C foreign key (USE_IDROLE_C) references T_ROLE (ROL_ID_C) on delete restrict on update restrict;
alter table T_TAG add constraint FK_TAG_IDUSER_C foreign key (TAG_IDUSER_C) references T_USER (USE_ID_C) on delete restrict on update restrict;

insert into T_USER(USE_ID_C, USE_IDLOCALE_C, USE_IDROLE_C, USE_USERNAME_C, USE_PASSWORD_C, USE_EMAIL_C, USE_THEME_C, USE_FIRSTCONNECTION_B, USE_CREATEDATE_D, USE_PRIVATEKEY_C) values('admin', 'en', 'admin', 'admin', '$2y$10$xg0EEKVUehutDI1m6qQhVeFz7SMQMl1jQzjf2KkVsR2c7aV2vyyjK', 'admin@localhost', 'default.less', true, NOW(), 'AdminPk');
insert into T_USER(USE_ID_C, USE_IDROLE_C, USE_USERNAME_C, USE_PASSWORD_C, USE_EMAIL_C, USE_CREATEDATE_D, USE_PRIVATEKEY_C) values('guest', 'user', 'guest', '', 'guest@localhost', NOW(), 'GuestPk');
```

The first block creates the table by specifying the column names/types, default values, and which one is the primary key. The second block adds connections between certain columns of various tables. The third block adds two hardcoded entries to the USER table.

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

Then we can add some logic to a NEW dbupdate-XXX-0.sql file (if the current last one is dbupdate-041-0.sql, we would add dbupdate-042-0.sql) to register the new table, and even add a hardcoded entry:

```sql
create memory table T_BOOK (
    BOOK_TITLE varchar(100) not null,
    BOOK_AUTHOR_NAME varchar(100) not null,
    BOOK_PAGE_COUNT integer,
    BOOK_ISBN integer,
    primary key (BOOK_TITLE)
);

insert into T_BOOK(BOOK_TITLE, BOOK_AUTHOR_NAME, BOOK_PAGE_COUNT, BOOK_ISBN)
values ("To Kill a Mockingbird", "Harper Lee", 281, 9780060194994);
```

> NOTE: the SQL syntax required by the APIs used may be **insanely** picky, and require each command to be on a single line.

We would also have to update the three `config.properties` files. Each of these files includes a statement like `db.version=27`. Whenever we add a new SQL file, we'll have to increment the version number.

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
            Query q = em.createQuery("select b from Book b where b.title = :t");
            q.setParameter("t", title);
            return (User) q.getSingleResult();
        } catch (NoResultException e) {
            return null;
        }
   }
}
```

Both methods use the call `ThreadLocalContext.get().getEntityManager()` to obtain the object `em` that can be used to interface with the database. The `create` method initializes a new Book object, sets its fields, then places it in the database via an `em.persist` call. The `getBookWithTitle` method creates a query with a parameter `:t` that is set to the value of the title we are searching for. The `q.getSingleResult()` method makes the query and returns the first row that is found. If no row is found, the `try ... catch` ensures that null will be returned.