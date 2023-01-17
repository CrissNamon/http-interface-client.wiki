# HTTP methods
Interface methods must be annotated to work as Http requests.

There 4 annotations for basic Http methods:

- GET
- POST
- PUT
- DELETE

All annotations have one property required property `value()` for url path.

## Example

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
# Content-Type
Every annotation has `contentType()` which configures `Content-Type` header. It has default value `APPLICATION_JSON` which corresponds to `application/json`. You can choose different values:
- APPLICATION_JSON -> `application/json`,
- TEXT_PLAIN -> `text/plain`,
- MULTIPART -> `multipart/form-data`,
- FORM_ENCODED -> `application/x-www-form-urlencoded`

## Example
```java
public interface BookClient {

  @GET(value = "/book", contentType = RequestContent.MULTIPART)
  List<Book> getBooks();

}
```