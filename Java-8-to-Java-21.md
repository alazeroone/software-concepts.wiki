# 🚀 Evolution of Java: Key Features from Java 8 to Java 21

This page provides a concise overview of significant features introduced in major Java releases, from Java 8 to the latest Long-Term Support (LTS) release, Java 21. Understanding these updates is crucial for modern Java development.

---

## 📅 Key Java Version Features at a Glance

| Java Version | Release Date | Key Highlights                                          |
|--------------|--------------|---------------------------------------------------------|
| **Java 8** | Mar 2014     | Lambda Expressions, Stream API, Optional, New Date/Time API, Default Methods in Interfaces |
| **Java 11** | Sep 2018     | Standardized HTTP Client, `var` for Lambdas, New String/File Methods, ZGC, Removal of Java EE/CORBA |
| **Java 17** | Sep 2021     | Sealed Classes, Pattern Matching for `instanceof`, Record Classes, Stronger Encapsulation |
| **Java 21** | Sep 2023     | Virtual Threads, Sequenced Collections, Record Patterns, Pattern Matching for `switch`, Scoped Values (Preview) |

---

## ☕ Java 8 (LTS - March 2014)

Java 8 was a monumental release, bringing significant changes that embraced functional programming paradigms.

* **Lambda Expressions:** A concise way to represent anonymous functions, making code more readable and compact for functional interfaces.
    * *Example:* `list.forEach(n -> System.out.println(n))`
* **Functional Interfaces:** Interfaces with exactly one abstract method. They are the target types for lambda expressions. `@FunctionalInterface` annotation is used to mark them.
* **Stream API:** A powerful API for processing collections of objects in a functional style. It supports sequential and parallel operations like `filter`, `map`, `reduce`, `collect`.
    * *Example:* `list.stream().filter(n -> n > 5).map(n -> n * 2).collect(Collectors.toList())`
* **Default and Static Methods in Interfaces:** Allows adding methods with implementations to interfaces without breaking existing implementing classes. This enabled backward compatibility for adding new methods to existing interfaces like `Iterable.forEach()`.
* **Optional Class:** A container object used to contain non-null objects. It helps in avoiding `NullPointerException` by providing a clear way to indicate the presence or absence of a value.
    * *Example:* `Optional<String> name = Optional.ofNullable(getName());`
* **New Date and Time API (java.time package):** A comprehensive, immutable, and thread-safe API addressing the shortcomings of the old `java.util.Date` and `Calendar` classes. Includes `LocalDate`, `LocalTime`, `LocalDateTime`, `ZonedDateTime`, etc.
* **Method References:** A shorthand syntax for lambda expressions that refer to an existing method by its name.
    * *Example:* `list.forEach(System.out::println)`

---

## ☕ Java 11 (LTS - September 2018)

Java 11 was the first LTS release under the new six-month release cadence, focusing on cleanup and production-readiness.

* **HTTP Client (Standardized):** The new HTTP Client API (introduced as an incubator in Java 9) became standard. It supports HTTP/1.1 and HTTP/2 and WebSockets, providing a modern and efficient way to send HTTP requests.
    * *Example:* `HttpClient client = HttpClient.newHttpClient(); HttpRequest request = HttpRequest.newBuilder().uri(URI.create("https://example.com")).build();`
* **`var` for Lambda Parameters:** Allows using the `var` keyword in lambda expressions, improving readability in some cases (e.g., when annotations are needed).
    * *Example:* `(var s1, var s2) -> s1 + s2`
* **New String Methods:** Several useful methods added to the `String` class:
    * `isBlank()`: Checks if a string is empty or contains only whitespace.
    * `lines()`: Returns a stream of lines extracted from the string.
    * `strip()`, `stripLeading()`, `stripTrailing()`: More precise (Unicode-aware) methods for trimming whitespace than `trim()`.
    * `repeat(int count)`: Repeats the string `count` times.
* **New File Methods:** `Files.readString()` and `Files.writeString()` for easily reading/writing file contents as a `String`.
* **Launch Single-File Source-Code Programs:** You can directly run a single Java source code file with `java YourFile.java` without explicit compilation using `javac`.
* **ZGC (Z Garbage Collector):** An experimental, low-latency garbage collector designed for very large heaps with minimal pause times. (Promoted to production in later versions).
* **Removal of Java EE and CORBA Modules:** Modules deprecated in Java 9/10 were removed, making the JDK smaller.

---

## ☕ Java 17 (LTS - September 2021)

Java 17 is a significant LTS release, building on features previewed in interim releases and introducing new language constructs.

* **Sealed Classes (Standardized):** Restrict which other classes or interfaces can extend or implement them, providing more control over class hierarchies. This is useful for modeling algebraic data types.
    * *Example:* `public sealed class Shape permits Circle, Rectangle { ... }`
* **Pattern Matching for `instanceof` (Standardized):** Simplifies type checking and casting.
    * *Example:* `if (obj instanceof String s) { System.out.println(s.length()); }`
* **Pattern Matching for `switch` (Preview/Standardized in later minor updates):** Allows using patterns in `switch` expressions and statements, enabling more concise and expressive handling of different types or values.
* **Record Classes (Standardized):** A compact syntax for declaring data-carrier classes that automatically generate constructors, accessors, `equals()`, `hashCode()`, and `toString()`.
    * *Example:* `public record Point(int x, int y) {}`
* **Strongly Encapsulate JDK Internals:** Further restricts access to internal JDK APIs, promoting the use of standard APIs and improving long-term maintainability and security. The `--illegal-access` option from Java 9-16 is removed.
* **Enhanced Pseudo-Random Number Generators:** Provides new interfaces and implementations for PRNGs, improving their usability and allowing for easier interchangeability.
* **Restore Always-Strict Floating-Point Semantics:** Ensures consistent strict floating-point behavior across all platforms, restoring the strictness from before Java 1.2.

---

## ☕ Java 21 (LTS - September 2023)

Java 21 is the most recent LTS release, focusing heavily on concurrency improvements and further enhancements to pattern matching.

* **Virtual Threads (Standardized):** A groundbreaking feature that dramatically reduces the effort of writing, maintaining, and observing high-throughput concurrent applications. They are lightweight threads mapped to platform threads, allowing millions of concurrent tasks with minimal overhead.
    * *Key Concept:* Write blocking code, get non-blocking performance.
* **Sequenced Collections (Standardized):** Introduces new interfaces (`SequencedCollection`, `SequencedSet`, `SequencedMap`) to represent collections with a defined encounter order, providing uniform APIs for accessing first/last elements, reversing order, and adding/removing elements from ends.
    * *Example:* `myList.getFirst(); myList.addLast(newItem);`
* **Record Patterns (Standardized):** Allows for deconstructing record values in pattern matching, enabling deep matching of complex data structures. This works seamlessly with `instanceof` and `switch`.
    * *Example:* `if (obj instanceof Point(int x, int y)) { ... }`
* **Pattern Matching for `switch` (Standardized):** The full standardization of pattern matching for `switch` expressions and statements, allowing patterns (including record patterns and `null` handling) in `case` labels.
* **Unnamed Patterns and Variables (Preview):** Allows using `_` (underscore) to denote either an unnamed pattern that matches a record component without binding it to a name, or an unnamed variable that can be initialized but not used, reducing boilerplate.
* **Unnamed Classes and Instance Main Methods (Preview):** Aimed at simplifying the learning curve for beginners by allowing single-file programs without explicit class declarations or static `main` methods.
* **Scoped Values (Preview):** A simpler, safer, and more efficient alternative to `ThreadLocal` for sharing immutable data within a thread-local scope.
* **Structured Concurrency (Preview):** An API to simplify concurrent programming by treating groups of related tasks running in different threads as a single unit of work, improving error handling and cancellation.

---