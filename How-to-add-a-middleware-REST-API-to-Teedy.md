# Background

The REST APIs in this codebase allow communication between the frontend angular.js code (which manages the user view) and the backend Java code (which manages the underlying database and important utilities.) This article will attempt to explain the procedure for creating a new one.

Note: There are more complex ways to create a REST API with the tools we have, but at this moment, those are not explained in this article. Refer to the code from the other files in `docs-web/src/main/java/com/sismics/docs/rest/resource/` for examples.

# Existing example

Invocations of REST APIs are made in the frontend by calls like the following (from `UserGroup.js`):

```js
Restangular.one('user/list').get({
    sort_column: 1,
    asc: true
  }).then(function(data) {
    $scope.users = data.users;
  });
```

This call makes a GET request to the API at the path user/list with parameters `sort_column = 1` and `asc = true`. In this case, the GET request returns a JSON array of all users (each of them also represented as JSON object) which the angular.js function stores in `$scope.users`. The relevant excerpt of code for this API is as follows (from `UserResource.java`):

```Java
@Path("/user")
public class UserResource extends BaseResource {
...
    @GET
    @Path("list")
    public Response list(
            @QueryParam("sort_column") Integer sortColumn,
            @QueryParam("asc") Boolean asc,
            @QueryParam("group") String groupName) {
        if (!authenticate()) {
            throw new ForbiddenClientException();
        }
        
        JsonArrayBuilder users = Json.createArrayBuilder();
        SortCriteria sortCriteria = new SortCriteria(sortColumn, asc);

        // Validate the group
        String groupId = null;
        if (!Strings.isNullOrEmpty(groupName)) {
            GroupDao groupDao = new GroupDao();
            Group group = groupDao.getActiveByName(groupName);
            if (group != null) {
                groupId = group.getId();
            }
        }
        
        UserDao userDao = new UserDao();
        List<UserDto> userDtoList = userDao.findByCriteria(new UserCriteria().setGroupId(groupId), sortCriteria);
        for (UserDto userDto : userDtoList) {
            users.add(Json.createObjectBuilder()
                    .add("id", userDto.getId())
                    .add("username", userDto.getUsername())
                    .add("email", userDto.getEmail())
                    .add("totp_enabled", userDto.getTotpKey() != null)
                    .add("storage_quota", userDto.getStorageQuota())
                    .add("storage_current", userDto.getStorageCurrent())
                    .add("create_date", userDto.getCreateTimestamp())
                    .add("disabled", userDto.getDisableTimestamp() != null));
        }
        
        JsonObjectBuilder response = Json.createObjectBuilder()
                .add("users", users);
        return Response.ok().entity(response.build()).build();
    }
}
...
```

We see that we have a class `UserResource` extending the `BaseResource` class, tagged by the `@Path("/user")` decorator. This means that any calls to APIs that start with `/user` refer to methods from this class. Inside of it is a method `list` which is tagged with the decorator `@GET` (meaning it is a GET request) and `@Path("list")` meaning that the path to invoke this API is `/user/list`. 

We next see that the list method has 3 arguments tagged with the `@QueryParam` decorator, which correspond to our inputs from the `Restangular.one` call. However, one of them (`group`) was not provided, which is why the implementation had to check whether each input was null or not. In this case, the implementation built up a JSON array called `users`, then returned it inside of the JSON object with the field name `"users"`.

# Steps to add a new REST API

This article will walk through the steps of creating a fake API `BookResource.java`, assuming that a `BookDao.java` exists and has methods that can create/access/modify Book objects from the database.

## Create the file

First, we create the class `BookResource.java` in a file with the necessary imports, and make sure to add the path decorator we'll want to use to later reference our API:

```Java
package com.sismics.docs.rest.resource;
import javax.json.JsonObjectBuilder;
import javax.ws.rs.*;
... // Add other imports

@Path("/book")
class BookResource extends BasicResource {
}
```

## Adding a GET request

Let's say we now want to look up the author of a certain Book, and our BookDao has a method that returns the Book object with a certain title using the API `/book/find_author`. We can write the following method inside of our class:

```Java
@GET
@PATH("find_author")
public Response lookupAuthorOfBook(
   @QueryParam("title") String title) {
   
   // Invoke backend methods to find the book with the title
   BookDao bookDao = new BookDao();
   Book book = BookDao.getBookWithTitle(title);

   // Set up a default response if the book was not found
   String result;
   if (book == null) {
      result = "Title Not Found";

   // Otherwise, extract the author name from the book object
   } else {
      result = book.authorName;
   }

   // Build and return the JSON response
   JsonObjectBuilder response = Json.createObjectBuilder();
   response.add("status", "ok");
   response.add("author_name", result);
   return response
}
```

Now, suppose we make the following call in our frontend:

```js
Restangular.one('book/find_author').get({
    title: "The Martian",
  }).then(function(data) {
    $scope.answer = data.author_name;
  });
```

This would make an API call for the author of "The Martian", and therefore return the following JSON object: `{"status": "ok", "author_name": "Andy Weir"}`. The latter parameter would then get stored in a scope variable called `answer`.

## Adding a POST request

Let's say we now want to add a new book to our database using the API `/book/add`. We can write the following method inside of our class:

```Java
@POST
@PATH("add")
public Response addNewBook(
   @FormParam("title") String title,
   @FormParam("author_name") String authorName,
   @FormParam("page_count") Integer pageCount,
   @FormParam("isbn") Integer isbn) {
   
   // Create a new Book object
   Book book = new Book(title, authorName, pageCount, isbn);
   
   // Invoke a backend method to add this object to the database
   BookDao bookDao = new BookDao();
   bookDao.create(book);

   // Return a JSON response indicating that the addition was successful
   JsonObjectBuilder response = Json.createObjectBuilder()
   response.add("status", "ok");
   return Response.ok().entity(response.build()).build();
}
```

## Testing the API

Now let us test this API. We will create a new file `TestBookResource.java` in the folder `docs-web/src/test/java/com/sismics/docs/rest/`. It will have the following format:

```java
package com.sismics.docs.rest;
import org.junit.Assert;
import org.junit.Test;
... // Add other imports

public class TestBookResource extends BaseJerseyTest {
}
``` 

Now we can add in various test functions. Each of them should take in no arguments and be preceded by the decorator `@Test`. For this example, we will only have one test function:

```java
@Test
public void testBookResource() {
   // Our database has no books in it yet.
   // Verify that the response for a title not in the database is "Title Not Found"
   JsonObject json = target().path("/book/find_author").request()
                                                       .queryParam("title", "Romeo & Juliet")
                                                       .get(JsonObject.class);
   Assert.assertEquals("ok", json.getString("status"));
   Assert.assertEquals("Title Not Found", json.getString("author_name"));

   // Add a new book using the POST API
   Response response = target().path("/book/add").request()
                                                 .put(Entity.form(new Form()
                                                 .param("title", "Romeo & Juliet")
                                                 .param("author_name", "William Shakespeare")
                                                 .param("page_count", "184")
                                                 .param("isbn", "9791095798460")));
   Assert.assertEquals(Status.OK, Status.fromStatusCode(response.getStatus()));

   // Check that we can now retrieve the newly added book's author
   json = target().path("/book/find_author").request()
                                            .queryParam("title", "Romeo & Juliet")
                                            .get(JsonObject.class);
   Assert.assertEquals("ok", json.getString("status"));
   Assert.assertEquals("William Shakespeare", json.getString("author_name"));
}
``` 

Now, all future calls to `mvn test` should run this file, and it will also be run during all CI runs.