# Query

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

# Field

`@Field` is used with `RequestContent.FORM_ENCODED` to send body for `Content-Type: application/x-www-form-urlencoded`. It accepts only one property - name of this field in body. Every class used with `@Field` must contain properly working `toString()` method with will be used to encode object to use in body.

## Example
```java
public interface BookClient {
    @POST(value = "/book", contentType = RequestContent.FORM_ENCODED)
    Book createBookFromForm(@Field("title") String title);
}
```

```java
bookClient.createBookFromForm("The peripheral"); // Will make POST request with Content-Type: application/x-www-form-urlencoded and body title=the+peripheral
```

# Part
`@Field` is used with `RequestContent.MULTIPART` to send body for `Content-Type: multipart/form-data`. It accepts only one property - name of this part in body. This type of body supports only types, that implement `MultipartData` interface. You can use default `MultipartFile` class to send file or create your own type to define serialization of content.

## Example
```java
    @POST(value = "/book", contentType = RequestContent.MULTIPART)
    Book createBookFromFile(@Part("file") MultipartData file);
```

```java
    File file = new File("file.txt");
    MultipartData multipartFile = new MultipartFile(file.toPath());
    bookClient.createBookFromFile(multipartFile);
```
This example will make POST request with `Content-Type: multipart/form-data` and body:
```
--28268987088
Content-Disposition: form-data; name=
"file"; filename="file.txt"
Content-Type: text/plain


2fe15006a1dcd94b
59588d9ce7fc2fb1
5f943ef2663be25e


--28268987088--
```
