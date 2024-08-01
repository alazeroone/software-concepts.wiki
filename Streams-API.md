### [Streams API](./Programming-Languages/Java/Streams-API)

#### Overview

The Streams API in Java 8 is a powerful tool that allows functional-style operations on streams of elements, such as map-reduce transformations. It provides a high-level abstraction for processing sequences of elements and supports operations that are both declarative and chainable.

#### Key Concepts

1. **Stream**: A sequence of elements supporting sequential and parallel aggregate operations.
2. **Pipeline**: A sequence of stream operations, where each operation is either intermediate or terminal.

#### Stream Creation

Streams can be created from various data sources, such as collections, arrays, or I/O channels.

**Example**:
```java
List<String> list = Arrays.asList("a", "b", "c");
Stream<String> stream = list.stream();
```

#### Intermediate Operations

Intermediate operations return a new stream and are lazy, meaning they do not process the stream until a terminal operation is invoked.

1. **filter()**: Filters elements based on a predicate.
   ```java
   Stream<String> filtered = stream.filter(s -> s.startsWith("a"));
   ```

2. **map()**: Transforms elements using a function.
   ```java
   Stream<String> mapped = stream.map(String::toUpperCase);
   ```

3. **sorted()**: Sorts elements.
   ```java
   Stream<String> sorted = stream.sorted();
   ```

4. **distinct()**: Removes duplicate elements.
   ```java
   Stream<String> distinct = stream.distinct();
   ```

#### Terminal Operations

Terminal operations produce a result or a side-effect and mark the end of the stream.

1. **forEach()**: Iterates over each element.
   ```java
   stream.forEach(System.out::println);
   ```

2. **collect()**: Converts the stream into a collection or other data structure.
   ```java
   List<String> result = stream.collect(Collectors.toList());
   ```

3. **reduce()**: Performs a reduction on the elements.
   ```java
   Optional<String> concatenated = stream.reduce((s1, s2) -> s1 + s2);
   ```

4. **count()**: Returns the number of elements.
   ```java
   long count = stream.count();
   ```

5. **findFirst()**: Returns the first element.
   ```java
   Optional<String> first = stream.findFirst();
   ```

#### Parallel Streams

Streams can be processed in parallel to leverage multi-core architectures.

**Example**:
```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);
int sum = numbers.parallelStream().reduce(0, Integer::sum);
```

#### Example Use Case

```java
List<String> words = Arrays.asList("apple", "banana", "cherry", "date");
List<String> result = words.stream()
                           .filter(w -> w.length() > 5)
                           .map(String::toUpperCase)
                           .sorted()
                           .collect(Collectors.toList());

result.forEach(System.out::println); // Output: BANANA, CHERRY
```

---

The Streams API provides a flexible and expressive way to process sequences of elements. By using streams, you can write concise and readable code for complex data processing tasks.