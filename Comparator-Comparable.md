### Comparable and Comparator in Java

When working with collections in Java, it's common to encounter the need to sort objects. Java provides two interfaces, `Comparable` and `Comparator`, to help with this. Understanding how to use these interfaces effectively can greatly improve the flexibility and readability of your code. This wiki page explains the concepts of `Comparable` and `Comparator` in Java, including their differences, use cases, and examples.

#### Table of Contents
1. [Comparable Interface](#comparable-interface)
2. [Comparator Interface](#comparator-interface)
3. [Key Differences](#key-differences)
4. [Use Cases](#use-cases)
5. [Examples](#examples)
    - [Using Comparable](#using-comparable)
    - [Using Comparator](#using-comparator)
    - [Complex Examples](#complex-examples)
6. [Performance Considerations](#performance-considerations)
7. [Conclusion](#conclusion)

---

### Comparable Interface

The `Comparable` interface is used to define the natural ordering of objects. It has a single method, `compareTo`, which needs to be implemented by the class of objects you want to compare.

#### Method:
```java
int compareTo(T o);
```
- **Returns:** 
  - A negative integer, zero, or a positive integer as this object is less than, equal to, or greater than the specified object.

#### Example:
```java
public class Student implements Comparable<Student> {
    private int id;
    private String name;
    private double gpa;

    public Student(int id, String name, double gpa) {
        this.id = id;
        this.name = name;
        this.gpa = gpa;
    }

    @Override
    public int compareTo(Student other) {
        return this.id - other.id; // Natural ordering based on id
    }

    // Getters and toString() method...
}
```

### Comparator Interface

The `Comparator` interface provides a way to define multiple comparison strategies. Unlike `Comparable`, you don't modify the class whose objects you want to compare. Instead, you create separate classes that implement the `Comparator` interface.

#### Methods:
```java
int compare(T o1, T o2);
boolean equals(Object obj);
```
- **compare:** 
  - Compares its two arguments for order. Returns a negative integer, zero, or a positive integer as the first argument is less than, equal to, or greater than the second.
- **equals:** 
  - Indicates whether some other object is "equal to" this comparator.

#### Example:
```java
public class StudentNameComparator implements Comparator<Student> {
    @Override
    public int compare(Student s1, Student s2) {
        return s1.getName().compareTo(s2.getName());
    }
}
```

### Key Differences

- **Comparable** is used for natural ordering of objects and is implemented by the class of objects being compared.
- **Comparator** is used for custom ordering and can be implemented in a separate class. Multiple comparators can be created for different comparison strategies.

### Use Cases

- **Comparable:** Use when there is a single, natural way to order the objects (e.g., ordering by ID).
- **Comparator:** Use when you need multiple ways to order objects, or when you cannot modify the class to implement `Comparable` (e.g., ordering by name, age, etc.).

### Examples

#### Using Comparable
```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        List<Student> students = new ArrayList<>();
        students.add(new Student(2, "Alice", 3.5));
        students.add(new Student(1, "Bob", 3.8));
        students.add(new Student(3, "Charlie", 3.2));

        Collections.sort(students);
        System.out.println(students);
    }
}
```

#### Using Comparator
```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        List<Student> students = new ArrayList<>();
        students.add(new Student(2, "Alice", 3.5));
        students.add(new Student(1, "Bob", 3.8));
        students.add(new Student(3, "Charlie", 3.2));

        Collections.sort(students, new StudentNameComparator());
        System.out.println(students);
    }
}
```

### Complex Examples

#### Multiple Comparators
Sometimes, you might need to compare objects using multiple criteria. This can be achieved by creating multiple comparator classes or using lambda expressions and method references (Java 8+).

##### Example: Comparing by GPA and then by Name
```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        List<Student> students = new ArrayList<>();
        students.add(new Student(2, "Alice", 3.5));
        students.add(new Student(1, "Bob", 3.8));
        students.add(new Student(3, "Alice", 3.2));

        // Comparator to compare by GPA
        Comparator<Student> gpaComparator = new Comparator<Student>() {
            @Override
            public int compare(Student s1, Student s2) {
                return Double.compare(s1.getGpa(), s2.getGpa());
            }
        };

        // Comparator to compare by GPA and then by Name
        Comparator<Student> gpaThenNameComparator = gpaComparator
            .thenComparing(new Comparator<Student>() {
                @Override
                public int compare(Student s1, Student s2) {
                    return s1.getName().compareTo(s2.getName());
                }
            });

        Collections.sort(students, gpaThenNameComparator);
        System.out.println(students);
    }
}
```

##### Using Lambdas and Method References
```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        List<Student> students = new ArrayList<>();
        students.add(new Student(2, "Alice", 3.5));
        students.add(new Student(1, Bob", 3.8));
        students.add(new Student(3, "Alice", 3.2));

        Comparator<Student> gpaComparator = Comparator.comparingDouble(Student::getGpa);
        Comparator<Student> gpaThenNameComparator = gpaComparator
            .thenComparing(Student::getName);

        Collections.sort(students, gpaThenNameComparator);
        System.out.println(students);
    }
}
```

### Performance Considerations

- **Comparable:** Sorting using `Comparable` is generally more efficient as the comparison logic is part of the object itself.
- **Comparator:** While `Comparator` can add a bit of overhead due to additional objects and method calls, it provides much-needed flexibility and separation of concerns.

### Conclusion

Understanding and using `Comparable` and `Comparator` appropriately can make your code more flexible and maintainable. `Comparable` is simpler to use for natural ordering, while `Comparator` provides powerful ways to implement multiple comparison strategies without altering the object's class.

---


For more detailed information, you can refer to the [official Java documentation](https://docs.oracle.com/javase/8/docs/api/java/lang/Comparable.html) for `Comparable` and [official Java documentation](https://docs.oracle.com/javase/8/docs/api/java/util/Comparator.html) for `Comparator`.