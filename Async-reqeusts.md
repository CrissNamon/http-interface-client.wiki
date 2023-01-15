## About
You can create async requests using ``CompletableFuture``. Just wrap you response class with ``CompletableFuture``.

## Example
```java
public interface BookClient {

  @GET("/book")
  CompletableFuture<List<Book>> getBooksAsync();

}

bookClient.getBooksAsync()
    .whenComplete((books, throwable) -> System.out.println(books))
    .get();
```