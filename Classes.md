### [Object-Oriented Programming (OOP) Concepts: Classes](./Programming-Fundamentals/Object-Oriented-Programming/Classes)

#### Definition

A class is a blueprint for creating objects. It defines a data type by bundling data and methods that work on the data into one single unit.

#### Characteristics

1. **Attributes**: Variables that hold the state of the object.
2. **Methods**: Functions that define the behavior of the object.
3. **Constructors**: Special methods used to initialize objects.

#### Example

```java
public class Car {
    // Attributes
    private String color;
    private String model;
    private int year;
    
    // Constructor
    public Car(String color, String model, int year) {
        this.color = color;
        this.model = model;
        this.year = year;
    }
    
    // Method
    public void displayDetails() {
        System.out.println("Model: " + model + ", Color: " + color + ", Year: " + year);
    }
    
    // Getters and Setters
    public String getColor() {
        return color;
    }
    
    public void setColor(String color) {
        this.color = color;
    }
    
    public String getModel() {
        return model;
    }
    
    public void setModel(String model) {
        this.model = model;
    }
    
    public int getYear() {
        return year;
    }
    
    public void setYear(int year) {
        this.year = year;
    }
}
```

#### Usage

```java
public class Main {
    public static void main(String[] args) {
        // Creating an object
        Car car1 = new Car("Red", "Toyota", 2021);
        
        // Accessing methods
        car1.displayDetails();
        
        // Modifying attributes
        car1.setColor("Blue");
        car1.displayDetails();
    }
}
```

---

Classes are the fundamental building blocks of object-oriented programming. They allow the creation of objects that encapsulate data and behavior, promoting code reusability and modularity.