# Response

``Response`` wrapper class can be used to wrap response body, status and raw response to one object. Just specify ``Response`` as a return type in interface method.

## Example

```java
public interface BookClient {

  @GET("/book")
  Response<List<Book>> getBooksWrapped();

}

Response<List<Book>> allBooksWrapped = bookClient.getBooksWrapped();
System.out.println("Is wrapped error: " + allBooksWrapped.isError());
System.out.println("Raw unwrapped: " + allBooksWrapped.raw());
System.out.println("Unwrapped: " + allBooksWrapped.get());

```
