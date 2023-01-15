# Query

## About
Query parameters can be created with ``@Query`` annotation. It accepts only one property - name of this parameter in url. Every class used with ``@Query`` must contain properly working ``toString()`` method with will be used to encode object to use in url.

## Example
```java
public interface BookClient {
    @GET("/book")
    List<Book> getBooks(@Query("page") Integer page);
}
```

``getBooks(Integer page)`` will make GET request to ``BASE_URL/book?page={page}``

Example: ``getBooks(5)`` will make GET request to ``BASE_URL/book?page=5``

# Path

## About
Path parameters can be created with ``@Path`` annotation. It accepts only one property - name of this path parameter in url. Every class used with ``@Path`` must contain properly working ``toString()`` method with will be used to encode object to use in url.

## Example
```java
public interface BookClient {
    @GET("/book/{id}")
    Book getBook(@Path("id") Integer id);
}
```

``getBook(Integer id)`` will make GET request to ``BASE_URL/book/{id}``

Example: ``getBook(5)`` will make GET request to ``BASE_URL/book/5``

# Header

## About
Header parameters can be created with ``@Header`` annotation. It accepts only one property - name of this header. Every class used with ``@Header`` must contain properly working ``toString()`` method with will be used to encode object to use in header.

## Example
```java
public interface BookClient {
    @GET("/book")
    Book getBook(@Header("id") Integer id);
}
```

``getBook(Integer id)`` will make GET request to ``BASE_URL/book`` with ``id: {id}`` header.

Example: ``getBook(5)`` will make GET request to ``BASE_URL/book`` with ``id: 5`` header.

# Body

## About
You can add body to requests with ``@Body`` annotation. It has no properties. ``BodyEncoder`` will be used to encode parameter value to String for request.

## Example
```java
public class Book {
    private final String title;

    public Book(String title) {
      this.title = title;
    }
}

public interface BookClient {
    @POST("/book")
    void createBook(@Body Book newBook);
}
```

```java
Book newBook = new Book("The peripheral");
createBook(newBook); // Will make POST request to BASE_URL/book with body: {"title": "The peripheral"}
```