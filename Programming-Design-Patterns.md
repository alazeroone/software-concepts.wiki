### [Programming Design Patterns: Creational](./Software-Engineering/Programming-Design-Patterns/Creational)

Creational design patterns deal with object creation mechanisms, trying to create objects in a manner suitable for the situation. These patterns abstract the instantiation process, making the system independent of how its objects are created, composed, and represented.

#### 1. **Abstract Factory Pattern**

**Definition**: Provides an interface for creating families of related or dependent objects without specifying their concrete classes.

**Benefits**:
- Promotes consistency among related objects.
- Supports interchangeable product families.

**Example**:
```java
interface GUIFactory {
    Button createButton();
    Checkbox createCheckbox();
}

class WindowsFactory implements GUIFactory {
    public Button createButton() {
        return new WindowsButton();
    }
    public Checkbox createCheckbox() {
        return new WindowsCheckbox();
    }
}

class MacFactory implements GUIFactory {
    public Button createButton() {
        return new MacButton();
    }
    public Checkbox createCheckbox() {
        return new MacCheckbox();
    }
}
```

#### 2. **Builder Pattern**

**Definition**: Separates the construction of a complex object from its representation, allowing the same construction process to create different representations.

**Benefits**:
- Simplifies object creation.
- Provides control over the construction process.

**Example**:
```java
class Meal {
    private String drink;
    private String mainCourse;
    private String side;

    private Meal(MealBuilder builder) {
        this.drink = builder.drink;
        this.mainCourse = builder.mainCourse;
        this.side = builder.side;
    }

    public static class MealBuilder {
        private String drink;
        private String mainCourse;
        private String side;

        public MealBuilder setDrink(String drink) {
            this.drink = drink;
            return this;
        }

        public MealBuilder setMainCourse(String mainCourse) {
            this.mainCourse = mainCourse;
            return this;
        }

        public MealBuilder setSide(String side) {
            this.side = side;
            return this;
        }

        public Meal build() {
            return new Meal(this);
        }
    }
}

// Usage
Meal meal = new Meal.MealBuilder()
                   .setDrink("Cola")
                   .setMainCourse("Burger")
                   .setSide("Fries")
                   .build();
```

#### 3. **Factory Method Pattern**

**Definition**: Defines an interface for creating an object but lets subclasses alter the type of objects that will be created.

**Benefits**:
- Encapsulates object creation.
- Promotes loose coupling.

**Example**:
```java
abstract class Dialog {
    public void renderWindow() {
        Button okButton = createButton();
        okButton.render();
    }

    protected abstract Button createButton();
}

class WindowsDialog extends Dialog {
    @Override
    protected Button createButton() {
        return new WindowsButton();
    }
}

class HtmlDialog extends Dialog {
    @Override
    protected Button createButton() {
        return new HtmlButton();
    }
}
```

#### 4. **Prototype Pattern**

**Definition**: Specifies the kind of objects to create using a prototypical instance, and creates new objects by copying this prototype.

**Benefits**:
- Reduces the cost of creating objects.
- Simplifies the creation of complex objects.

**Example**:
```java
abstract class Shape implements Cloneable {
    private String id;
    protected String type;

    abstract void draw();

    public String getType(){
        return type;
    }

    public String getId() {
        return id;
    }

    public void setId(String id) {
        this.id = id;
    }

    public Object clone() {
        Object clone = null;
        try {
            clone = super.clone();
        } catch (CloneNotSupportedException e) {
            e.printStackTrace();
        }
        return clone;
    }
}

class Rectangle extends Shape {
    public Rectangle(){
        type = "Rectangle";
    }

    @Override
    public void draw() {
        System.out.println("Inside Rectangle::draw() method.");
    }
}

class Circle extends Shape {
    public Circle(){
        type = "Circle";
    }

    @Override
    public void draw() {
        System.out.println("Inside Circle::draw() method.");
    }
}

// Usage
ShapeCache.loadCache();

Shape clonedShape = (Shape) ShapeCache.getShape("1");
System.out.println("Shape : " + clonedShape.getType());
```

#### 5. **Singleton Pattern**

**Definition**: Ensures a class has only one instance and provides a global point of access to it.

**Benefits**:
- Controls access to the sole instance.
- Reduces memory overhead.

**Example**:
```java
public class Singleton {
    private static Singleton instance;

    private Singleton() {}

    public static Singleton getInstance() {
        if (instance == null) {
            instance = new Singleton();
        }
        return instance;
    }
}

// Usage
Singleton singleton = Singleton.getInstance();
```

---

These creational patterns help manage the complexities of object creation, making your code more flexible, reusable, and maintainable. Each pattern addresses different aspects of object creation, providing various approaches to suit specific needs and scenarios.