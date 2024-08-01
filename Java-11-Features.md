### New Features in Java 11

Java 11, released in September 2018, brought several new features and enhancements that significantly improve developer productivity and application performance. This page provides a detailed overview of the key features introduced in Java 11.

#### Table of Contents
1. [Introduction](#introduction)
2. [New Language Features](#new-language-features)
    - [Local-Variable Syntax for Lambda Parameters](#local-variable-syntax-for-lambda-parameters)
3. [New APIs](#new-apis)
    - [String Methods](#string-methods)
    - [File Methods](#file-methods)
    - [Collection toArray](#collection-toarray)
4. [Performance Improvements](#performance-improvements)
5. [Deprecations and Removals](#deprecations-and-removals)
6. [HTTP Client](#http-client)
7. [Nest-Based Access Control](#nest-based-access-control)
8. [Flight Recorder](#flight-recorder)
9. [Best Practices](#best-practices)
10. [Conclusion](#conclusion)

---

### Introduction

Java 11 is a long-term support (LTS) release, which means it receives extended support from Oracle. It introduced numerous new features, APIs, and improvements that make the language more powerful and efficient for developers.

### New Language Features

#### Local-Variable Syntax for Lambda Parameters

Java 11 extends the `var` keyword to lambda expressions, allowing local-variable syntax for lambda parameters. This feature enhances code readability and consistency.

##### Example:

```java
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> list = List.of("a", "b", "c");
        list.forEach((var item) -> System.out.println(item));
    }
}
```

### New APIs

#### String Methods

Java 11 introduced several new methods in the `String` class to simplify common tasks.

- **`isBlank()`**: Checks if a string is empty or contains only whitespace.
- **`lines()`**: Returns a stream of lines extracted from the string.
- **`strip()`, `stripLeading()`, `stripTrailing()`**: Removes leading and trailing whitespace.
- **`repeat(int n)`**: Repeats the string `n` times.

##### Example:

```java
public class Main {
    public static void main(String[] args) {
        String str = " Hello, Java 11 ";
        System.out.println(str.isBlank()); // false
        System.out.println(str.strip()); // "Hello, Java 11"
        System.out.println(str.stripLeading()); // "Hello, Java 11 "
        System.out.println(str.stripTrailing()); // " Hello, Java 11"
        System.out.println("Java\n11".lines().count()); // 2
        System.out.println("Hello ".repeat(3)); // "Hello Hello Hello "
    }
}
```

#### File Methods

Java 11 added new methods to the `Files` class for reading and writing strings to files.

- **`writeString(Path path, CharSequence csq, OpenOption... options)`**: Writes a string to a file.
- **`readString(Path path)`**: Reads the content of a file as a string.

##### Example:

```java
import java.nio.file.Files;
import java.nio.file.Path;

public class Main {
    public static void main(String[] args) throws Exception {
        Path path = Files.writeString(Files.createTempFile("demo", ".txt"), "Java 11 Features");
        String content = Files.readString(path);
        System.out.println(content); // "Java 11 Features"
    }
}
```

#### Collection toArray

Java 11 introduced an overloaded `toArray` method in the `Collection` interface, which simplifies converting a collection to an array.

##### Example:

```java
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> list = List.of("a", "b", "c");
        String[] array = list.toArray(String[]::new);
        for (String s : array) {
            System.out.println(s);
        }
    }
}
```

### Performance Improvements

Java 11 includes several performance enhancements, particularly in garbage collection and startup time. These improvements contribute to better application performance and resource management.

### Deprecations and Removals

Java 11 removed some features that were deprecated in earlier versions:

- **Java EE and CORBA Modules**: The Java EE (Java Platform, Enterprise Edition) and CORBA (Common Object Request Broker Architecture) modules were removed.
- **Nashorn JavaScript Engine**: Deprecated and planned for removal in future releases.

### HTTP Client

The new HTTP client API, introduced as an incubator in Java 9 and standardized in Java 11, provides a modern way to perform HTTP requests.

##### Example:

```java
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;

public class Main {
    public static void main(String[] args) throws Exception {
        HttpClient client = HttpClient.newHttpClient();
        HttpRequest request = HttpRequest.newBuilder()
            .uri(new URI("https://api.github.com"))
            .build();

        HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
        System.out.println(response.body());
    }
}
```

### Nest-Based Access Control

Java 11 introduced nest-based access control, which allows classes that are logically grouped together (nested classes) to access each other's private members without requiring synthetic bridge methods.

### Flight Recorder

Java Flight Recorder (JFR) is a profiling tool for collecting diagnostic and profiling data about a running Java application. It is designed to have minimal performance overhead.

### Best Practices

1. **Utilize New String Methods**: Simplify string manipulation tasks with new methods like `isBlank()`, `strip()`, and `repeat()`.
2. **Adopt the New HTTP Client**: Use the modern HTTP client API for performing HTTP requests efficiently.
3. **Leverage Local-Variable Syntax in Lambdas**: Improve code readability with `var` in lambda parameters.
4. **Explore New File Methods**: Simplify file I/O operations with `writeString` and `readString`.

### Conclusion

Java 11 brings a host of new features and enhancements that streamline development and improve performance. By adopting these new features, developers can write more efficient, readable, and maintainable code. Java 11, as an LTS release, also ensures long-term support, making it a stable and reliable choice for production applications.

---

For more detailed information, you can refer to the [official Java documentation](https://docs.oracle.com/en/java/javase/11/) for Java 11.