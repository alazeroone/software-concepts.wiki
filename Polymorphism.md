### [Object-Oriented Programming (OOP) Concepts: Polymorphism](./Programming-Fundamentals/Object-Oriented-Programming/Polymorphism)

#### Definition

Polymorphism is an OOP concept that allows objects of different classes to be treated as objects of a common superclass. It provides a way to perform a single action in different forms.

#### Types of Polymorphism

1. **Compile-time Polymorphism (Static Binding)**
   - **Definition**: Achieved by method overloading or operator overloading. The method to be invoked is determined at compile-time.
   - **Example**:
     ```java
     class MathUtils {
         int add(int a, int b) {
             return a + b;
         }
         
         double add(double a, double b) {
             return a + b;
         }
     }
     ```

2. **Runtime Polymorphism (Dynamic Binding)**
   - **Definition**: Achieved by method overriding. The method to be invoked is determined at runtime.
   - **Example**:
     ```java
     class Animal {
         void sound() {
             System.out.println("Animal makes a sound");
         }
     }

     class Dog extends Animal {
         void sound() {
             System.out.println("Dog barks");
         }
     }

     class Cat extends Animal {
         void sound() {
             System.out.println("Cat meows");
         }
     }

     public class Main {
         public static void main(String[] args) {
             Animal myDog = new Dog();
             Animal myCat = new Cat();
             
             myDog.sound(); // Output: Dog barks
             myCat.sound(); // Output: Cat meows
         }
     }
     ```

#### Advantages

1. **Flexibility**: One interface, multiple implementations.
2. **Maintainability**: Easier to maintain and extend.
3. **Reusability**: Code can be reused through inheritance and interfaces.

#### Example

```java
class Shape {
    void draw() {
        System.out.println("Drawing a shape");
    }
}

class Circle extends Shape {
    void draw() {
        System.out.println("Drawing a circle");
    }
}

class Rectangle extends Shape {
    void draw() {
        System.out.println("Drawing a rectangle");
    }
}

public class Main {
    public static void main(String[] args) {
        Shape shape1 = new Circle();
        Shape shape2 = new Rectangle();
        
        shape1.draw(); // Output: Drawing a circle
        shape2.draw(); // Output: Drawing a rectangle
    }
}
```

---

Polymorphism is a fundamental concept in OOP that enhances flexibility and reusability. It allows for methods to be used in different ways based on the object, enabling dynamic method binding and simplifying code maintenance and extension.