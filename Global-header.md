# Static headers
You can set headers for all requests while ``WebClient`` creation. This type of headers can't be changed later and should be used only for static headers.

## Example
```java
public class Main {

  public static void main(String... args) throws ExecutionException, InterruptedException {

    BookClient bookClient = WebClient.of(BookClient.class)
        .baseUrl("https://63c306edb0c286fbe5f7e9d4.mockapi.io/api/v1")
        // Add Content-Type header
        .header("Content-Type", "application/json")
        .create();
  }
}
```

# Dynamic headers
Unlike static headers dynamic headers can be changed later. To add dynamic header you can use Supplier<String> there you can specify function to generate header value. Header value will be created before every request.

## Example
```java
public class Main {

  public static void main(String... args) throws ExecutionException, InterruptedException {

    BookClient bookClient = WebClient.of(BookClient.class)
        .baseUrl("https://63c306edb0c286fbe5f7e9d4.mockapi.io/api/v1")
        // Set Authorization header and update token before every request
        .header("Authorization", Main::authorizationBearerToken)
        .create();
  }

  // Function to create Bearer token dynamically
  public static String authorizationBearerToken() {
    return "Bearer token";
  }
}
```