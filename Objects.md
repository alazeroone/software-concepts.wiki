### [Object-Oriented Programming (OOP) Concepts: Objects](./Programming-Fundamentals/Object-Oriented-Programming/Objects)

#### Definition

An object is an instance of a class. It encapsulates data and behavior defined by the class, providing a concrete implementation of the class.

#### Characteristics

1. **State**: Represented by attributes (fields or properties) of the object.
2. **Behavior**: Defined by methods (functions) of the object.
3. **Identity**: A unique reference to the object in memory.

#### Example

```java
public class Dog {
    // Attributes
    private String name;
    private int age;
    
    // Constructor
    public Dog(String name, int age) {
        this.name = name;
        this.age = age;
    }
    
    // Method
    public void bark() {
        System.out.println(name + " is barking.");
    }
}

// Creating and using objects
public class Main {
    public static void main(String[] args) {
        Dog dog1 = new Dog("Buddy", 3);
        Dog dog2 = new Dog("Max", 5);
        
        dog1.bark(); // Output: Buddy is barking.
        dog2.bark(); // Output: Max is barking.
    }
}
```

#### Usage

1. **Instantiation**: Creating an object using the `new` keyword.
   ```java
   Dog dog1 = new Dog("Buddy", 3);
   ```

2. **Method Invocation**: Calling a method on an object.
   ```java
   dog1.bark();
   ```

3. **Accessing Attributes**: Using getter and setter methods to access and modify object attributes.
   ```java
   dog1.setName("Rocky");
   System.out.println(dog1.getName());
   ```

---

Objects are the core entities in object-oriented programming, providing a concrete implementation of classes and enabling interaction through encapsulated data and behavior. They promote modularity and reusability in code.