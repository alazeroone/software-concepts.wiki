### [Object-Oriented Programming (OOP) Concepts: Inheritance](./Programming-Fundamentals/Object-Oriented-Programming/Inheritance)

#### Definition

Inheritance is an OOP concept where one class (child or subclass) inherits properties and behaviors (fields and methods) from another class (parent or superclass).

#### Characteristics

1. **Reusability**: Reuse existing code from parent classes.
2. **Method Overriding**: Child class can provide a specific implementation of a method already defined in its parent class.
3. **Hierarchical Representation**: Establishes a relationship between base and derived classes.

#### Types of Inheritance

1. **Single Inheritance**: One class inherits from one parent class.
   ```java
   class Animal {
       void eat() {
           System.out.println("This animal eats food.");
       }
   }

   class Dog extends Animal {
       void bark() {
           System.out.println("Dog barks.");
       }
   }
   ```

2. **Multiple Inheritance**: A class inherits from more than one parent class (not directly supported in Java but achievable via interfaces).
   ```java
   interface Canine {
       void bark();
   }

   interface Pet {
       void play();
   }

   class Dog implements Canine, Pet {
       public void bark() {
           System.out.println("Dog barks.");
       }

       public void play() {
           System.out.println("Dog plays.");
       }
   }
   ```

3. **Multilevel Inheritance**: A class inherits from a class which itself inherits from another class.
   ```java
   class Animal {
       void eat() {
           System.out.println("This animal eats food.");
       }
   }

   class Mammal extends Animal {
       void breathe() {
           System.out.println("This mammal breathes air.");
       }
   }

   class Dog extends Mammal {
       void bark() {
           System.out.println("Dog barks.");
       }
   }
   ```

4. **Hierarchical Inheritance**: Multiple classes inherit from one parent class.
   ```java
   class Animal {
       void eat() {
           System.out.println("This animal eats food.");
       }
   }

   class Dog extends Animal {
       void bark() {
           System.out.println("Dog barks.");
       }
   }

   class Cat extends Animal {
       void meow() {
           System.out.println("Cat meows.");
       }
   }
   ```

5. **Hybrid Inheritance**: A combination of two or more types of inheritance (achievable using interfaces in Java).

#### Example

```java
class Vehicle {
    String brand = "Ford";
    void honk() {
        System.out.println("Beep beep!");
    }
}

class Car extends Vehicle {
    String modelName = "Mustang";
}

public class Main {
    public static void main(String[] args) {
        Car myCar = new Car();
        myCar.honk();
        System.out.println(myCar.brand + " " + myCar.modelName);
    }
}
```

---

Inheritance is a powerful feature in OOP that promotes code reusability and establishes a natural hierarchy between classes. It allows new classes to inherit properties and methods from existing classes, facilitating easier maintenance and enhancement of code.