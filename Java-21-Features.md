### New Features in Java 21

Java 21, the latest LTS (Long-Term Support) release, brings a wealth of new features, enhancements, and improvements. This page provides a comprehensive overview of the key features introduced in Java 21.

#### Table of Contents
1. [Introduction](#introduction)
2. [Language Features](#language-features)
    - [Pattern Matching for switch Enhancements](#pattern-matching-for-switch-enhancements)
    - [Record Patterns](#record-patterns)
    - [String Templates](#string-templates)
3. [New APIs and Library Enhancements](#new-apis-and-library-enhancements)
    - [Sequenced Collections](#sequenced-collections)
    - [New Date-Time Methods](#new-date-time-methods)
4. [Deprecations and Removals](#deprecations-and-removals)
5. [Performance Improvements](#performance-improvements)
6. [Best Practices](#best-practices)
7. [Conclusion](#conclusion)

---

### Introduction

Java 21, as an LTS release, offers extended support and stability. It introduces several new features, language enhancements, and performance improvements, ensuring developers have access to the latest tools and capabilities for building robust and efficient applications.

### Language Features

#### Pattern Matching for switch Enhancements

Java 21 enhances pattern matching for `switch`, allowing more complex and expressive patterns. These enhancements improve code readability and maintainability.

##### Example:

```java
public class Main {
    public static void main(String[] args) {
        Object obj = "Hello, Java 21";

        switch (obj) {
            case String s && s.length() > 5 -> System.out.println("Long string: " + s);
            case Integer i -> System.out.println("Integer: " + i);
            default -> System.out.println("Unknown type");
        }
    }
}
```

#### Record Patterns

Record patterns in Java 21 allow deconstructing record values in pattern matching, providing a concise way to work with record components.

##### Example:

```java
public class Main {
    public static void main(String[] args) {
        record Point(int x, int y) {}
        Point p = new Point(1, 2);

        if (p instanceof Point(int x, int y)) {
            System.out.println("Point coordinates: " + x + ", " + y);
        }
    }
}
```

#### String Templates

String templates offer a new way to handle string interpolation, making it easier to construct strings with embedded expressions.

##### Example:

```java
public class Main {
    public static void main(String[] args) {
        String name = "Java";
        int version = 21;

        String message = STR."Welcome to \{name} \{version}";
        System.out.println(message); // Outputs: Welcome to Java 21
    }
}
```

### New APIs and Library Enhancements

#### Sequenced Collections

Sequenced collections provide a new interface that extends both `List` and `Deque`, allowing elements to be added or removed from both ends.

##### Example:

```java
import java.util.SequencedCollection;
import java.util.ArrayDeque;

public class Main {
    public static void main(String[] args) {
        SequencedCollection<Integer> seqCollection = new ArrayDeque<>();
        seqCollection.addFirst(1);
        seqCollection.addLast(2);
        System.out.println(seqCollection); // Outputs: [1, 2]
    }
}
```

#### New Date-Time Methods

Java 21 introduces new methods in the `java.time` package to simplify common date-time operations.

##### Example:

```java
import java.time.LocalDate;

public class Main {
    public static void main(String[] args) {
        LocalDate date = LocalDate.now();
        LocalDate nextMonth = date.plus(1, ChronoUnit.MONTHS);
        System.out.println("Next month: " + nextMonth);
    }
}
```

### Deprecations and Removals

Java 21 continues to deprecate and remove outdated features to streamline the language and standard library:

- **Security Manager:** Deprecated for removal in a future release.
- **Binding of Null to Optional:** Several methods have been updated to handle `null` more explicitly.

### Performance Improvements

Java 21 includes various performance enhancements, especially in the areas of garbage collection, runtime optimizations, and the JVM. These improvements help in reducing latency, increasing throughput, and enhancing the overall efficiency of Java applications.

### Best Practices

1. **Use Pattern Matching for Switch:** Simplify complex conditional logic with enhanced pattern matching.
2. **Leverage Record Patterns:** Use record patterns to work with record components more effectively.
3. **Adopt String Templates:** Utilize string templates for cleaner and more readable string interpolation.
4. **Utilize Sequenced Collections:** Take advantage of sequenced collections for operations that require list and deque capabilities.
5. **Explore New Date-Time Methods:** Simplify date-time operations with new methods in the `java.time` package.

### Conclusion

Java 21 introduces significant new features and improvements that make the language more powerful, expressive, and efficient. By adopting these new features, developers can write more readable, maintainable, and performant Java code. As an LTS release, Java 21 also ensures long-term stability and support, making it an ideal choice for production applications.

---

For more detailed information, you can refer to the [official Java documentation](https://docs.oracle.com/en/java/javase/21/) for Java 21.