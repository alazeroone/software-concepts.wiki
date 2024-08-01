### [Object-Oriented Programming (OOP) Concepts: Encapsulation](./Programming-Fundamentals/Object-Oriented-Programming/Encapsulation)

#### Definition

Encapsulation is an OOP concept that restricts direct access to an object's data and methods. It bundles the data (attributes) and methods (functions) that operate on the data into a single unit, typically a class, and controls access to that data through access modifiers.

#### Characteristics

1. **Data Hiding**: Prevents external code from directly accessing internal object data.
2. **Access Modifiers**: Keywords that set the visibility of classes, methods, and variables (e.g., private, protected, public).

#### Benefits

1. **Security**: Protects object integrity by preventing unauthorized access and modification.
2. **Modularity**: Enhances code organization by bundling related data and behavior.
3. **Maintainability**: Simplifies maintenance by providing a clear structure for data and operations.

#### Implementation

1. **Private Fields**: Declare class attributes as private.
2. **Public Methods**: Provide public getter and setter methods to access and modify private attributes.

#### Example

```java
public class Person {
    // Private fields
    private String name;
    private int age;
    
    // Constructor
    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }
    
    // Public getter method for name
    public String getName() {
        return name;
    }
    
    // Public setter method for name
    public void setName(String name) {
        this.name = name;
    }
    
    // Public getter method for age
    public int getAge() {
        return age;
    }
    
    // Public setter method for age
    public void setAge(int age) {
        if (age > 0) {
            this.age = age;
        }
    }
}

// Usage
public class Main {
    public static void main(String[] args) {
        Person person = new Person("John", 25);
        person.setAge(30);
        System.out.println("Name: " + person.getName());
        System.out.println("Age: " + person.getAge());
    }
}
```

---

Encapsulation is a core principle in OOP that helps protect an object's integrity and promotes a modular, maintainable codebase. By using private fields and public methods, encapsulation controls access to an object's data and ensures that it is used appropriately.