Interface methods must be annotated to work as Http requests.

There 4 annotations for basic Http methods:

- GET
- POST
- PUT
- DELETE

All annotations have only one property for url path.

Examples:

```java
public interface BookClient {

  @GET("/book")
  List<Book> getBooks();

  @POST("/book")
  Book createBook();

  @PUT("/book")
  Book updateBook();

  @DELETE("/book")
  void deleteBook();

}

```