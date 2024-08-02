### Overview of Garbage Collection in Java

#### Table of Contents
1. [Overview](#overview)
2. [Generational Garbage Collection](#generational-garbage-collection)
3. [Types of Garbage Collectors](#types-of-garbage-collectors)
4. [Garbage Collection Process](#garbage-collection-process)
5. [Garbage Collection Phases](#garbage-collection-phases)
6. [Configuring Garbage Collection](#configuring-garbage-collection)
7. [Manual Garbage Collection](#manual-garbage-collection)
8. [Best Practices](#best-practices)
9. [Monitoring and Tuning](#monitoring-and-tuning)
10. [Resources](#resources)

---

### Overview
Garbage collection (GC) in Java is the process of automatically reclaiming memory by identifying and disposing of objects that are no longer in use. This helps prevent memory leaks and optimizes memory usage.

### Generational Garbage Collection
Java uses a generational approach to garbage collection, dividing the heap into different regions based on the age of objects:

1. **Young Generation**:
    - Contains short-lived objects.
    - Divided into three areas: Eden Space, Survivor Space 0 (S0), and Survivor Space 1 (S1).
    - Most objects are created in the Eden Space. When it fills up, a Minor GC occurs, moving surviving objects to the Survivor Spaces.

2. **Old Generation**:
    - Contains long-lived objects that have survived multiple Minor GCs.
    - When the Old Generation fills up, a Major GC (also called Full GC) occurs, which is more expensive than a Minor GC.

3. **Permanent Generation (PermGen) / Metaspace**:
    - Stores metadata about classes and methods.
    - In Java 8 and later, Metaspace replaces PermGen and is not part of the heap. It grows dynamically as needed.

### Types of Garbage Collectors

1. **Serial Garbage Collector**:
    - Single-threaded collector.
    - Suitable for small applications with limited memory and CPU resources.

2. **Parallel Garbage Collector (Throughput Collector)**:
    - Uses multiple threads for both Minor and Major GC.
    - Aims to maximize throughput and is suitable for applications with medium to large-sized datasets.

3. **CMS (Concurrent Mark-Sweep) Garbage Collector**:
    - Focuses on minimizing GC pauses.
    - Runs concurrently with the application threads, making it suitable for applications that require low-latency GC.

4. **G1 (Garbage-First) Garbage Collector**:
    - Aims to meet predictable pause-time goals.
    - Divides the heap into regions and prioritizes garbage collection in regions with the most garbage.

5. **Z Garbage Collector (ZGC)**:
    - Low-latency collector introduced in Java 11.
    - Scalable and designed to handle heaps ranging from a few gigabytes to multiple terabytes.

### Garbage Collection Process

1. **Minor GC**:
    - Occurs when the Eden Space fills up.
    - Copies surviving objects from Eden Space to Survivor Spaces or from one Survivor Space to another.
    - Moves long-lived objects to the Old Generation.

2. **Major GC / Full GC**:
    - Occurs when the Old Generation fills up.
    - Performs a complete garbage collection, including the Young Generation.
    - Compacts the Old Generation to reduce fragmentation.

### Garbage Collection Phases
1. **Marking**: Identifies which objects are still in use and which are not.
2. **Sweeping**: Deletes unused objects and frees up memory.
3. **Compacting**: Moves objects to eliminate fragmentation and ensure that memory is contiguous.

### Configuring Garbage Collection

#### Command-Line Options
Garbage collection can be configured using JVM command-line options. Here are some commonly used options:

1. **Selecting a Garbage Collector**:
    - **Serial GC**: `-XX:+UseSerialGC`
    - **Parallel GC**: `-XX:+UseParallelGC`
    - **CMS GC**: `-XX:+UseConcMarkSweepGC`
    - **G1 GC**: `-XX:+UseG1GC`
    - **ZGC**: `-XX:+UseZGC`

2. **Heap Size Configuration**:
    - Initial heap size: `-Xms<size>`
    - Maximum heap size: `-Xmx<size>`
    - Example: `-Xms512m -Xmx2g` (sets initial heap size to 512MB and maximum heap size to 2GB)

3. **Young Generation Size**:
    - Initial size: `-XX:NewSize=<size>`
    - Maximum size: `-XX:MaxNewSize=<size>`

4. **Metaspace Size (Java 8 and later)**:
    - Initial Metaspace size: `-XX:MetaspaceSize=<size>`
    - Maximum Metaspace size: `-XX:MaxMetaspaceSize=<size>`

5. **GC Logging**:
    - Enable GC logging: `-Xlog:gc`
    - Log to a file: `-Xlog:gc*:file=<filename>`

6. **G1 GC Configuration**:
    - Set pause time goal: `-XX:MaxGCPauseMillis=<time>`
    - Example: `-XX:MaxGCPauseMillis=200` (sets a target maximum pause time of 200 milliseconds)

### Example Configuration

```plaintext
java -Xms1g -Xmx4g -XX:+UseG1GC -XX:MaxGCPauseMillis=200 -Xlog:gc*:file=gc.log MyApp
```
- Sets initial heap size to 1GB and maximum heap size to 4GB.
- Uses the G1 Garbage Collector with a maximum GC pause time target of 200 milliseconds.
- Logs garbage collection events to `gc.log`.

### Manual Garbage Collection
In Java, you can manually suggest to the JVM that it perform garbage collection by calling the `System.gc()` method or `Runtime.getRuntime().gc()`. However, it is important to note that these calls do not guarantee that the garbage collector will actually be invoked immediately. The JVM is free to ignore these suggestions.

#### Methods to Trigger Garbage Collection

1. **Using `System.gc()`**
   ```java
   System.gc();
   ```

2. **Using `Runtime.getRuntime().gc()`**
   ```java
   Runtime.getRuntime().gc();
   ```

#### Example Code
Here’s an example demonstrating how to manually trigger garbage collection:

```java
public class GCDemo {
    public static void main(String[] args) {
        // Creating objects
        for (int i = 0; i < 1000; i++) {
            MyClass obj = new MyClass();
        }

        // Suggesting JVM to run garbage collector
        System.out.println("Requesting garbage collection");
        System.gc();

        // Another way to suggest garbage collection
        System.out.println("Requesting garbage collection using Runtime");
        Runtime.getRuntime().gc();
    }
}

class MyClass {
    @Override
    protected void finalize() throws Throwable {
        System.out.println("MyClass object is being garbage collected");
        super.finalize();
    }
}
```

### Best Practices
- **Avoid Manual GC Calls**: It is generally best to let the JVM handle garbage collection automatically. The JVM's garbage collector is optimized for performance and can make better decisions about when to run GC.
- **Resource Management**: Use try-with-resources or explicit resource management to handle resource cleanup, rather than relying on garbage collection.
- **Profiling and Tuning**: Use profiling tools and garbage collection logs to monitor and tune your application's memory management, rather than manually invoking garbage collection.

### Monitoring and Tuning
- **JVisualVM**: A monitoring and performance analysis tool that comes with the JDK. It provides insights into heap usage, garbage collection activity, and more.
- **Garbage Collection Logs**: Analyzing GC logs can help identify performance bottlenecks and fine-tune GC settings.
- **Profiling Tools**: Tools like YourKit, JProfiler, and VisualVM can help profile memory usage and optimize the application.

### Resources
- [Java Garbage Collection Tuning Guide](https://docs.oracle.com/javase/8/docs/technotes/guides/vm/gctuning/)
- [Java Performance: The Definitive Guide](https://www.amazon.com/Java-Performance-Definitive-Guide-Getting/dp/1449358454)
- [Garbage Collection Handbook](https://www.amazon.com/Garbage-Collection-Handbook-Management-Algorithms/dp/1420082795)
- [Java Performance Tuning](https://www.amazon.com/Java-Performance-Tuning-Jack-Shirazi/dp/0596000154)

---

This expert-level wiki page provides a comprehensive guide to garbage collection in Java, covering generational garbage collection, types of garbage collectors, the garbage collection process, configuration, manual garbage collection, best practices, and monitoring and tuning.