Sure, let's start with the **SOLID Principles** page.

### [SOLID Principles](./Software-Engineering/SOLID-Principles)

The SOLID principles are a set of five design principles aimed at making software designs more understandable, flexible, and maintainable. These principles help developers to avoid common pitfalls in software design and to build robust and scalable systems.

#### Single Responsibility Principle (SRP)

**Definition**: A class should have only one reason to change, meaning it should have only one job or responsibility.

**Benefits**:
- Enhances code readability and maintainability.
- Simplifies debugging and testing.
- Reduces the risk of unintended side-effects when making changes.

**Example**:
```java
// Violation of SRP
class Employee {
    public void calculatePay() {
        // Calculation logic
    }
    public void saveEmployee() {
        // Database saving logic
    }
}

// Adherence to SRP
class Employee {
    // Employee attributes and methods
}

class PayCalculator {
    public void calculatePay(Employee employee) {
        // Calculation logic
    }
}

class EmployeeRepository {
    public void saveEmployee(Employee employee) {
        // Database saving logic
    }
}
```

#### Open/Closed Principle (OCP)

**Definition**: Software entities should be open for extension but closed for modification.

**Benefits**:
- Promotes code reusability.
- Makes the system more robust to changes.
- Facilitates easy addition of new features without affecting existing functionality.

**Example**:
```java
// Violation of OCP
class GraphicEditor {
    public void drawShape(Shape shape) {
        if (shape.getType().equals("circle")) {
            drawCircle((Circle) shape);
        } else if (shape.getType().equals("rectangle")) {
            drawRectangle((Rectangle) shape);
        }
    }

    private void drawCircle(Circle circle) {
        // Drawing logic
    }

    private void drawRectangle(Rectangle rectangle) {
        // Drawing logic
    }
}

// Adherence to OCP
abstract class Shape {
    abstract void draw();
}

class Circle extends Shape {
    @Override
    void draw() {
        // Drawing logic
    }
}

class Rectangle extends Shape {
    @Override
    void draw() {
        // Drawing logic
    }
}

class GraphicEditor {
    public void drawShape(Shape shape) {
        shape.draw();
    }
}
```

#### Liskov Substitution Principle (LSP)

**Definition**: Objects of a superclass should be replaceable with objects of a subclass without affecting the correctness of the program.

**Benefits**:
- Ensures that a subclass can stand in for its superclass without introducing errors.
- Promotes the use of polymorphism.
- Enhances code reliability and consistency.

**Example**:
```java
// Violation of LSP
class Bird {
    public void fly() {
        // Flying logic
    }
}

class Ostrich extends Bird {
    @Override
    public void fly() {
        throw new UnsupportedOperationException("Ostriches can't fly");
    }
}

// Adherence to LSP
interface Bird {
    void move();
}

class FlyingBird implements Bird {
    @Override
    public void move() {
        fly();
    }

    private void fly() {
        // Flying logic
    }
}

class Ostrich implements Bird {
    @Override
    public void move() {
        walk();
    }

    private void walk() {
        // Walking logic
    }
}
```

#### Interface Segregation Principle (ISP)

**Definition**: No client should be forced to depend on methods it does not use. Instead of one large interface, many small interfaces are preferred based on groups of methods with specific requirements.

**Benefits**:
- Reduces the impact of changes.
- Promotes the use of specific and relevant interfaces.
- Simplifies the implementation of classes.

**Example**:
```java
// Violation of ISP
interface Worker {
    void work();
    void eat();
}

class HumanWorker implements Worker {
    @Override
    public void work() {
        // Working logic
    }

    @Override
    public void eat() {
        // Eating logic
    }
}

class RobotWorker implements Worker {
    @Override
    public void work() {
        // Working logic
    }

    @Override
    public void eat() {
        throw new UnsupportedOperationException("Robots don't eat");
    }
}

// Adherence to ISP
interface Workable {
    void work();
}

interface Eatable {
    void eat();
}

class HumanWorker implements Workable, Eatable {
    @Override
    public void work() {
        // Working logic
    }

    @Override
    public void eat() {
        // Eating logic
    }
}

class RobotWorker implements Workable {
    @Override
    public void work() {
        // Working logic
    }
}
```

#### Dependency Inversion Principle (DIP)

**Definition**: High-level modules should not depend on low-level modules. Both should depend on abstractions. Abstractions should not depend on details. Details should depend on abstractions.

**Benefits**:
- Decouples high-level and low-level modules.
- Enhances module interchangeability.
- Simplifies testing and maintenance.

**Example**:
```java
// Violation of DIP
class LightBulb {
    public void turnOn() {
        // Turn on the light
    }

    public void turnOff() {
        // Turn off the light
    }
}

class Switch {
    private LightBulb lightBulb;

    public Switch() {
        this.lightBulb = new LightBulb();
    }

    public void operate() {
        if (isOn) {
            lightBulb.turnOff();
        } else {
            lightBulb.turnOn();
        }
    }
}

// Adherence to DIP
interface Switchable {
    void turnOn();
    void turnOff();
}

class LightBulb implements Switchable {
    @Override
    public void turnOn() {
        // Turn on the light
    }

    @Override
    public void turnOff() {
        // Turn off the light
    }
}

class Switch {
    private Switchable device;

    public Switch(Switchable device) {
        this.device = device;
    }

    public void operate() {
        if (isOn) {
            device.turnOff();
        } else {
            device.turnOn();
        }
    }
}
```

---
