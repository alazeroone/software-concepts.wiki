### Functional API in Java

The introduction of the Functional API in Java 8 has revolutionized how developers can work with data and collections. This API includes features like lambda expressions, method references, and functional interfaces, which facilitate a more functional programming style within Java.


Before Java 8, if we wanted to pass behavior—say, to sort a list or run a task—we had to use anonymous inner classes.
 But that came with problems:
* Too much boilerplate code, making it hard to read.
* Every inner class generated its own .class file, increasing memory footprint.
* And at runtime, these were slower and put more pressure on the garbage collector.
* Java 8 introduced Functional Interfaces to solve this. A functional interface has exactly one abstract method, which makes it compatible with lambda expressions.
###  This gave us:
* Cleaner syntax – just write the behavior directly.
* Better performance – no extra class files; the JVM uses invokedynamic.
* Memory efficiency – lambda instances can be reused.
* GC-friendly code – stateless, no heavy object allocations.
* For example, instead of writing a 10-line anonymous class for a comparator, now we can do it in one line with a lambda.
* We also have an annotation: @FunctionalInterface, which ensures the interface follows the single abstract method rule—great for compile-time safety.
### Best practices:
* Keep lambdas short and stateless.
* Use @FunctionalInterface to avoid misuse.
* Avoid functional interfaces if you need multiple abstract methods—that’s a code smell.
* Bottom line:
*  Functional Interfaces help us write less code, with better performance and cleaner design. They are core to Java’s move toward functional programming.

#### Table of Contents
1. [Introduction](#introduction)
2. [Key Functional Interfaces](#key-functional-interfaces)
    - [Predicate](#predicate)
    - [Function](#function)
    - [Consumer](#consumer)
    - [Supplier](#supplier)
    - [UnaryOperator](#unaryoperator)
    - [BinaryOperator](#binaryoperator)
3. [Using Functional Interfaces](#using-functional-interfaces)
4. [Stream API](#stream-api)
    - [Creating Streams](#creating-streams)
    - [Intermediate Operations](#intermediate-operations)
    - [Terminal Operations](#terminal-operations)
    - [Examples](#examples)
5. [Method References](#method-references)
6. [Default and Static Methods](#default-and-static-methods)
7. [Benefits of Functional API](#benefits-of-functional-api)
8. [Conclusion](#conclusion)

---

### Introduction

The Functional API in Java allows for a more declarative style of programming, focusing on what needs to be done rather than how to do it. This approach is facilitated by lambda expressions, method references, and a set of functional interfaces that can be used with the Stream API to process data in a functional manner.

### Key Functional Interfaces

Java's functional interfaces are part of the `java.util.function` package. They are designed to provide target types for lambda expressions and method references.

#### Predicate

The `Predicate` interface represents a boolean-valued function of one argument.

```java
@FunctionalInterface
public interface Predicate<T> {
    boolean test(T t);
}
```

#### Example:

```java
Predicate<String> isEmpty = String::isEmpty;
System.out.println(isEmpty.test("")); // true
```

#### Function

The `Function` interface represents a function that accepts one argument and produces a result.

```java
@FunctionalInterface
public interface Function<T, R> {
    R apply(T t);
}
```

#### Example:

```java
Function<String, Integer> stringLength = String::length;
System.out.println(stringLength.apply("hello")); // 5
```

#### Consumer

The `Consumer` interface represents an operation that accepts a single input argument and returns no result.

```java
@FunctionalInterface
public interface Consumer<T> {
    void accept(T t);
}
```

#### Example:

```java
Consumer<String> print = System.out::println;
print.accept("hello");
```

#### Supplier

The `Supplier` interface represents a supplier of results.

```java
@FunctionalInterface
public interface Supplier<T> {
    T get();
}
```

#### Example:

```java
Supplier<String> supplier = () -> "hello";
System.out.println(supplier.get()); // hello
```

#### UnaryOperator

The `UnaryOperator` interface represents an operation on a single operand that produces a result of the same type as its operand.

```java
@FunctionalInterface
public interface UnaryOperator<T> extends Function<T, T> {
}
```

#### Example:

```java
UnaryOperator<Integer> square = x -> x * x;
System.out.println(square.apply(5)); // 25
```

#### BinaryOperator

The `BinaryOperator` interface represents an operation upon two operands of the same type, producing a result of the same type as the operands.

```java
@FunctionalInterface
public interface BinaryOperator<T> extends BiFunction<T, T, T> {
}
```

#### Example:

```java
BinaryOperator<Integer> multiply = (a, b) -> a * b;
System.out.println(multiply.apply(2, 3)); // 6
```

### Using Functional Interfaces

Functional interfaces are used throughout the Java API. They can be implemented using lambda expressions, method references, or traditional anonymous classes. Here are a few examples:

#### Example 1: Using `Predicate`

```java
List<String> names = Arrays.asList("Alice", "Bob", "Charlie");
names.removeIf(name -> name.startsWith("A"));
System.out.println(names); // [Bob, Charlie]
```

#### Example 2: Using `Function`

```java
List<String> names = Arrays.asList("Alice", "Bob", "Charlie");
List<Integer> lengths = names.stream()
                             .map(String::length)
                             .collect(Collectors.toList());
System.out.println(lengths); // [5, 3, 7]
```

### Stream API

The Stream API provides a powerful way to process collections of data in a functional style. Streams support many operations that can be pipelined to produce complex data processing sequences.

#### Creating Streams

Streams can be created from various data sources, such as collections, arrays, or I/O channels.

```java
List<String> names = Arrays.asList("Alice", "Bob", "Charlie");
Stream<String> stream = names.stream();
```

#### Intermediate Operations

Intermediate operations transform a stream into another stream. They are always lazy, meaning they do not execute until a terminal operation is invoked.

- **Filter:** Filters elements based on a predicate.
  ```java
  Stream<String> filtered = stream.filter(name -> name.startsWith("A"));
  ```
  
- **Map:** Transforms elements using a function.
  ```java
  Stream<Integer> lengths = stream.map(String::length);
  ```
  
- **Sorted:** Sorts elements based on a comparator.
  ```java
  Stream<String> sorted = stream.sorted();
  ```

#### Terminal Operations

Terminal operations produce a result or a side effect. They trigger the processing of the stream pipeline.

- **Collect:** Collects elements into a collection.
  ```java
  List<String> collected = stream.collect(Collectors.toList());
  ```
  
- **ForEach:** Performs an action for each element.
  ```java
  stream.forEach(System.out::println);
  ```
  
- **Reduce:** Reduces elements to a single value.
  ```java
  int sum = stream.map(String::length)
                  .reduce(0, Integer::sum);
  ```

#### Examples

##### Example 1: Filtering and Mapping a Stream

```java
List<String> names = Arrays.asList("Alice", "Bob", "Charlie");
List<String> result = names.stream()
                           .filter(name -> name.contains("o"))
                           .map(String::toUpperCase)
                           .collect(Collectors.toList());
System.out.println(result); // [BOB]
```

##### Example 2: Finding the Maximum Value

```java
List<Integer> numbers = Arrays.asList(3, 5, 1, 2, 4);
Optional<Integer> max = numbers.stream()
                               .max(Integer::compareTo);
max.ifPresent(System.out::println); // 5
```

### Method References

Method references provide a way to refer to methods without invoking them. They are a shorthand notation of a lambda expression that executes just one method.

#### Types of Method References:

1. Reference to a static method:
   ```java
   ClassName::staticMethodName
   ```

2. Reference to an instance method of a particular object:
   ```java
   object::instanceMethodName
   ```

3. Reference to an instance method of an arbitrary object of a particular type:
   ```java
   ClassName::instanceMethodName
   ```

4. Reference to a constructor:
   ```java
   ClassName::new
   ```

#### Example:

```java
List<String> names = Arrays.asList("Alice", "Bob", "Charlie");
names.forEach(System.out::println);
```

### Default and Static Methods

Java 8 introduced default and static methods in interfaces. These methods provide concrete implementations in interfaces.

#### Default Methods

Default methods allow you to add new methods to interfaces without breaking existing implementations.

```java
public interface MyInterface {
    default void defaultMethod() {
        System.out.println("Default method");
    }
}
```

#### Static Methods

Static methods in interfaces can be called without an instance of the interface.

```java
public interface MyInterface {
    static void staticMethod() {
        System.out.println("Static method");
    }
}
```

### Benefits of Functional API

1. **Conciseness:** Reduces boilerplate code.
2. **Readability:** Code becomes more expressive and readable.
3. **Parallel Processing:** Simplifies writing parallel and concurrent code.
4. **Functional Programming:** Encourages a functional programming style.

### Conclusion

The Functional API in Java is a powerful tool that allows for a more declarative and functional style of programming. By understanding and effectively using lambda expressions, functional interfaces, and the Stream API, developers can write more concise, readable, and maintainable code.

---

For more detailed information, you can refer to the [official Java documentation](https://docs.oracle.com/javase/8/docs/api/java/util/function/package-summary.html) for the `java.util.function` package and the [Java Stream API documentation](https://docs.oracle.com/javase/8/docs/api/java/util/stream/package-summary.html).