# Static base url
If your base url is static you can specify it using simple String while ``WebClient`` creation.

## Example
```java
BookClient bookClient = WebClient.of(BookClient.class)
        .baseUrl("https://63c306edb0c286fbe5f7e9d4.mockapi.io/api/v1") //Specify url here
        .create();
```

# Dynamic base url
If your base url is not static (if you are using Service Discovery for example) you can specify it using Supplier<String>. Url will be updated before every request.

## Example
```java
BookClient bookClient = WebClient.of(BookClient.class)
    .baseUrl(MyClass::getServiceURL) //Specify url supplier here
    .create();

public String getServiceURL() {
    return "https://63c306edb0c286fbe5f7e9d4.mockapi.io/api/v1";
}
```