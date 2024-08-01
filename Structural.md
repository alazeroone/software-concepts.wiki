### [Programming Design Patterns: Structural](./Software-Engineering/Programming-Design-Patterns/Structural)

Structural design patterns simplify the design by identifying a simple way to realize relationships between entities. These patterns focus on how classes and objects can be combined to form larger structures.

#### 1. **Adapter Pattern**

**Definition**: Converts the interface of a class into another interface clients expect. Adapter lets classes work together that couldn't otherwise because of incompatible interfaces.

**Benefits**:
- Promotes reusability.
- Simplifies code by allowing integration of existing classes.

**Example**:
```java
// Existing class
class Adaptee {
    public void specificRequest() {
        System.out.println("Specific request.");
    }
}

// Target interface
interface Target {
    void request();
}

// Adapter class
class Adapter implements Target {
    private Adaptee adaptee;

    public Adapter(Adaptee adaptee) {
        this.adaptee = adaptee;
    }

    @Override
    public void request() {
        adaptee.specificRequest();
    }
}

// Usage
Adaptee adaptee = new Adaptee();
Target target = new Adapter(adaptee);
target.request();
```

#### 2. **Bridge Pattern**

**Definition**: Decouples an abstraction from its implementation so that the two can vary independently.

**Benefits**:
- Enhances flexibility and scalability.
- Promotes loose coupling.

**Example**:
```java
// Abstraction
abstract class Shape {
    protected Color color;

    protected Shape(Color color) {
        this.color = color;
    }

    abstract void draw();
}

// Implementor
interface Color {
    void applyColor();
}

// Concrete Implementor
class RedColor implements Color {
    public void applyColor() {
        System.out.println("Applying red color");
    }
}

// Refined Abstraction
class Circle extends Shape {
    protected Circle(Color color) {
        super(color);
    }

    @Override
    void draw() {
        System.out.print("Circle filled with color ");
        color.applyColor();
    }
}

// Usage
Shape redCircle = new Circle(new RedColor());
redCircle.draw();
```

#### 3. **Composite Pattern**

**Definition**: Composes objects into tree structures to represent part-whole hierarchies. Composite lets clients treat individual objects and compositions of objects uniformly.

**Benefits**:
- Simplifies client code.
- Facilitates addition of new component types.

**Example**:
```java
interface Component {
    void operation();
}

class Leaf implements Component {
    public void operation() {
        System.out.println("Leaf operation");
    }
}

class Composite implements Component {
    private List<Component> children = new ArrayList<>();

    public void add(Component component) {
        children.add(component);
    }

    public void remove(Component component) {
        children.remove(component);
    }

    public void operation() {
        for (Component child : children) {
            child.operation();
        }
    }
}

// Usage
Component leaf1 = new Leaf();
Component leaf2 = new Leaf();
Composite composite = new Composite();
composite.add(leaf1);
composite.add(leaf2);
composite.operation();
```

#### 4. **Decorator Pattern**

**Definition**: Attaches additional responsibilities to an object dynamically. Decorators provide a flexible alternative to subclassing for extending functionality.

**Benefits**:
- Promotes single responsibility principle.
- Allows dynamic addition of responsibilities.

**Example**:
```java
interface Shape {
    void draw();
}

class Circle implements Shape {
    public void draw() {
        System.out.println("Drawing Circle");
    }
}

abstract class ShapeDecorator implements Shape {
    protected Shape decoratedShape;

    public ShapeDecorator(Shape decoratedShape) {
        this.decoratedShape = decoratedShape;
    }

    public void draw() {
        decoratedShape.draw();
    }
}

class RedShapeDecorator extends ShapeDecorator {
    public RedShapeDecorator(Shape decoratedShape) {
        super(decoratedShape);
    }

    public void draw() {
        decoratedShape.draw();
        setRedBorder(decoratedShape);
    }

    private void setRedBorder(Shape decoratedShape) {
        System.out.println("Border Color: Red");
    }
}

// Usage
Shape circle = new Circle();
Shape redCircle = new RedShapeDecorator(circle);
redCircle.draw();
```

#### 5. **Facade Pattern**

**Definition**: Provides a unified interface to a set of interfaces in a subsystem. Facade defines a higher-level interface that makes the subsystem easier to use.

**Benefits**:
- Simplifies client usage.
- Decouples clients from subsystem components.

**Example**:
```java
class SubsystemA {
    public void operationA() {
        System.out.println("SubsystemA operation");
    }
}

class SubsystemB {
    public void operationB() {
        System.out.println("SubsystemB operation");
    }
}

class Facade {
    private SubsystemA subsystemA;
    private SubsystemB subsystemB;

    public Facade() {
        subsystemA = new SubsystemA();
        subsystemB = new SubsystemB();
    }

    public void operation() {
        subsystemA.operationA();
        subsystemB.operationB();
    }
}

// Usage
Facade facade = new Facade();
facade.operation();
```

#### 6. **Flyweight Pattern**

**Definition**: Uses sharing to support large numbers of fine-grained objects efficiently.

**Benefits**:
- Reduces memory usage.
- Improves performance.

**Example**:
```java
interface Flyweight {
    void operation();
}

class ConcreteFlyweight implements Flyweight {
    private String intrinsicState;

    public ConcreteFlyweight(String intrinsicState) {
        this.intrinsicState = intrinsicState;
    }

    public void operation() {
        System.out.println("Flyweight with state: " + intrinsicState);
    }
}

class FlyweightFactory {
    private Map<String, Flyweight> flyweights = new HashMap<>();

    public Flyweight getFlyweight(String key) {
        if (!flyweights.containsKey(key)) {
            flyweights.put(key, new ConcreteFlyweight(key));
        }
        return flyweights.get(key);
    }
}

// Usage
FlyweightFactory factory = new FlyweightFactory();
Flyweight flyweight1 = factory.getFlyweight("state1");
Flyweight flyweight2 = factory.getFlyweight("state2");
flyweight1.operation();
flyweight2.operation();
```

#### 7. **Proxy Pattern**

**Definition**: Provides a surrogate or placeholder for another object to control access to it.

**Benefits**:
- Controls access to the real object.
- Enhances security and performance.

**Example**:
```java
interface RealSubject {
    void request();
}

class RealSubjectImpl implements RealSubject {
    public void request() {
        System.out.println("Real subject request");
    }
}

class Proxy implements RealSubject {
    private RealSubjectImpl realSubject;

    public void request() {
        if (realSubject == null) {
            realSubject = new RealSubjectImpl();
        }
        realSubject.request();
    }
}

// Usage
Proxy proxy = new Proxy();
proxy.request();
```

---

These structural patterns help in creating flexible and efficient designs by simplifying the relationships between objects. They address different structural aspects, making the code more modular, easier to understand, and maintainable.