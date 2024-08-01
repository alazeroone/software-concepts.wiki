### [Programming Design Patterns: Behavioral](./Software-Engineering/Programming-Design-Patterns/Behavioral)

Behavioral design patterns are concerned with algorithms and the assignment of responsibilities between objects. These patterns describe not just patterns of objects or classes but also the patterns of communication between them.

#### 1. **Chain of Responsibility Pattern**

**Definition**: Allows an object to send a command without knowing which object will handle the request, providing a chain of potential handlers.

**Benefits**:
- Reduces coupling.
- Simplifies request passing.

**Example**:
```java
abstract class Handler {
    protected Handler successor;

    public void setSuccessor(Handler successor) {
        this.successor = successor;
    }

    public abstract void handleRequest(String request);
}

class ConcreteHandler1 extends Handler {
    public void handleRequest(String request) {
        if (request.equals("R1")) {
            System.out.println("Handled by ConcreteHandler1");
        } else if (successor != null) {
            successor.handleRequest(request);
        }
    }
}

class ConcreteHandler2 extends Handler {
    public void handleRequest(String request) {
        if (request.equals("R2")) {
            System.out.println("Handled by ConcreteHandler2");
        } else if (successor != null) {
            successor.handleRequest(request);
        }
    }
}

// Usage
Handler handler1 = new ConcreteHandler1();
Handler handler2 = new ConcreteHandler2();
handler1.setSuccessor(handler2);

handler1.handleRequest("R1");
handler1.handleRequest("R2");
```

#### 2. **Command Pattern**

**Definition**: Encapsulates a request as an object, thereby allowing for parameterization of clients with queues, requests, and operations.

**Benefits**:
- Decouples the object that invokes the operation from the one that knows how to perform it.
- Supports undoable operations.

**Example**:
```java
interface Command {
    void execute();
}

class Light {
    public void turnOn() {
        System.out.println("Light is on");
    }
    public void turnOff() {
        System.out.println("Light is off");
    }
}

class TurnOnCommand implements Command {
    private Light light;

    public TurnOnCommand(Light light) {
        this.light = light;
    }

    public void execute() {
        light.turnOn();
    }
}

class TurnOffCommand implements Command {
    private Light light;

    public TurnOffCommand(Light light) {
        this.light = light;
    }

    public void execute() {
        light.turnOff();
    }
}

// Usage
Light light = new Light();
Command turnOn = new TurnOnCommand(light);
Command turnOff = new TurnOffCommand(light);

turnOn.execute();
turnOff.execute();
```

#### 3. **Interpreter Pattern**

**Definition**: Defines a grammatical representation for a language and an interpreter to deal with this grammar.

**Benefits**:
- Simplifies complex parsing.
- Enhances flexibility in adding new expressions.

**Example**:
```java
interface Expression {
    boolean interpret(String context);
}

class TerminalExpression implements Expression {
    private String data;

    public TerminalExpression(String data) {
        this.data = data;
    }

    public boolean interpret(String context) {
        return context.contains(data);
    }
}

class OrExpression implements Expression {
    private Expression expr1;
    private Expression expr2;

    public OrExpression(Expression expr1, Expression expr2) {
        this.expr1 = expr1;
        this.expr2 = expr2;
    }

    public boolean interpret(String context) {
        return expr1.interpret(context) || expr2.interpret(context);
    }
}

// Usage
Expression isMale = new TerminalExpression("John");
Expression isMarried = new TerminalExpression("Married");

Expression isMarriedMale = new OrExpression(isMale, isMarried);

System.out.println(isMarriedMale.interpret("John"));
System.out.println(isMarriedMale.interpret("Married Julie"));
```

#### 4. **Iterator Pattern**

**Definition**: Provides a way to access the elements of an aggregate object sequentially without exposing its underlying representation.

**Benefits**:
- Simplifies traversing through collections.
- Provides a consistent way to access elements.

**Example**:
```java
interface Iterator {
    boolean hasNext();
    Object next();
}

class NameRepository {
    public String[] names = {"John", "Paul", "George", "Ringo"};

    public Iterator getIterator() {
        return new NameIterator();
    }

    private class NameIterator implements Iterator {
        int index;

        public boolean hasNext() {
            return index < names.length;
        }

        public Object next() {
            if (this.hasNext()) {
                return names[index++];
            }
            return null;
        }
    }
}

// Usage
NameRepository namesRepository = new NameRepository();
for (Iterator iter = namesRepository.getIterator(); iter.hasNext();) {
    String name = (String) iter.next();
    System.out.println("Name : " + name);
}
```

#### 5. **Mediator Pattern**

**Definition**: Defines an object that encapsulates how a set of objects interact, promoting loose coupling by keeping objects from referring to each other explicitly.

**Benefits**:
- Simplifies communication between objects.
- Reduces dependencies between objects.

**Example**:
```java
interface Mediator {
    void sendMessage(String message, Colleague colleague);
}

abstract class Colleague {
    protected Mediator mediator;

    public Colleague(Mediator mediator) {
        this.mediator = mediator;
    }

    public abstract void receiveMessage(String message);
}

class ConcreteMediator implements Mediator {
    private Colleague colleague1;
    private Colleague colleague2;

    public void setColleague1(Colleague colleague1) {
        this.colleague1 = colleague1;
    }

    public void setColleague2(Colleague colleague2) {
        this.colleague2 = colleague2;
    }

    public void sendMessage(String message, Colleague colleague) {
        if (colleague == colleague1) {
            colleague2.receiveMessage(message);
        } else {
            colleague1.receiveMessage(message);
        }
    }
}

class ConcreteColleague1 extends Colleague {
    public ConcreteColleague1(Mediator mediator) {
        super(mediator);
    }

    public void receiveMessage(String message) {
        System.out.println("Colleague1 received: " + message);
    }
}

class ConcreteColleague2 extends Colleague {
    public ConcreteColleague2(Mediator mediator) {
        super(mediator);
    }

    public void receiveMessage(String message) {
        System.out.println("Colleague2 received: " + message);
    }
}

// Usage
ConcreteMediator mediator = new ConcreteMediator();
Colleague colleague1 = new ConcreteColleague1(mediator);
Colleague colleague2 = new ConcreteColleague2(mediator);

mediator.setColleague1(colleague1);
mediator.setColleague2(colleague2);

colleague1.receiveMessage("Hello from colleague1");
colleague2.receiveMessage("Hello from colleague2");
```

#### 6. **Memento Pattern**

**Definition**: Captures and externalizes an object's internal state so that it can be restored later, without violating encapsulation.

**Benefits**:
- Supports undo operations.
- Preserves encapsulation boundaries.

**Example**:
```java
class Memento {
    private String state;

    public Memento(String state) {
        this.state = state;
    }

    public String getState() {
        return state;
    }
}

class Originator {
    private String state;

    public void setState(String state) {
        this.state = state;
    }

    public String getState() {
        return state;
    }

    public Memento saveStateToMemento() {
        return new Memento(state);
    }

    public void getStateFromMemento(Memento memento) {
        state = memento.getState();
    }
}

class Caretaker {
    private List<Memento> mementoList = new ArrayList<>();

    public void add(Memento state) {
        mementoList.add(state);
    }

    public Memento get(int index) {
        return mementoList.get(index);
    }
}

// Usage
Originator originator = new Originator();
Caretaker caretaker = new Caretaker();

originator.setState("State #1");
originator.setState("State #2");
caretaker.add(originator.saveStateToMemento());

originator.setState("State #3");
caretaker.add(originator.saveStateToMemento());

originator.setState("State #4");
System.out.println("Current State: " + originator.getState());

originator.getStateFromMemento(caretaker.get(0));
System.out.println("First saved State: " + originator.getState());

originator.getStateFromMemento(caretaker.get(1));
System.out.println("Second saved State: " + originator.getState());
```

---

These behavioral patterns focus on communication and responsibility between objects. They help in creating flexible and reusable solutions for common interaction patterns, making the code easier to manage and extend.