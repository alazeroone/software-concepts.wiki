## 📊 JVM Internals – Mermaid Diagram

# ☕ JVM Internals

This page is designed for **quick interview prep** with key JVM concepts and a diagram for visual understanding.

---

## 📊 JVM Internals – Mermaid Diagram

```mermaid
graph TD
    A[JVM Architecture] --> B[Class Loading Subsystem]
    B --> B1[Loading - Reads .class files]
    B1 --> B2[Linking]
    B2 --> B2a[Verification - Ensures bytecode safety]
    B2a --> B2b[Preparation - Allocate static memory]
    B2b --> B2c[Resolution - Symbol to memory address]
    B2c --> B3[Initialization - Runs static initializers]

    A --> C[Runtime Data Areas]
    C --> C1[Method Area - Class metadata]
    C1 --> C2[Heap - Objects live here]
    C2 --> C3[Java Stack - Method frames per thread]
    C3 --> C4[PC Registers - Tracks next instruction]
    C4 --> C5[Native Method Stack - For native calls]

    A --> D[Execution Engine]
    D --> D1[Interpreter - Executes line-by-line]
    D1 --> D2[JIT Compiler - Hot code to native]
    D2 --> D3[Inline Caching - Optimized method calls]

    A --> E[JNI - Calls native libraries]

    A --> F[Garbage Collector]
    F --> F1[Young Gen - Eden and Survivor]
    F1 --> F2[Old Gen - Long-lived objects]
    F2 --> F3[Metaspace - Class metadata in Java 8+]
```

---

## 🧠 Key Concepts Summary

| **Component**            | **Purpose / Description**                                                              |
|--------------------------|-----------------------------------------------------------------------------------------|
| **Class Loading**        | Loads `.class` files into the JVM using a hierarchy of class loaders.                  |
| **Verification**         | Ensures bytecode correctness and type safety.                                          |
| **Preparation**          | Allocates memory for static variables and initializes default values.                  |
| **Resolution**           | Replaces symbolic references in constant pool with actual memory addresses.            |
| **Initialization**       | Executes static blocks and variable initializers.                                      |
| **Method Area**          | Stores class metadata, static fields, and runtime constant pool.                       |
| **Heap**                 | Stores all Java objects and arrays; managed by Garbage Collector.                      |
| **Java Stack**           | Contains method frames for local variables and operand stacks (1 per thread).          |
| **PC Register**          | Tracks current instruction address of each thread.                                     |
| **Native Method Stack**  | Handles native (non-Java) code execution via JNI.                                      |
| **Interpreter**          | Reads and executes bytecode line by line.                                              |
| **JIT Compiler**         | Compiles hot methods into native machine code for better performance.                  |
| **Inline Caching**       | Optimizes repeated method dispatches using cached target info.                         |
| **JNI (Native Interface)** | Allows Java code to call native libraries written in C or C++.                         |
| **Garbage Collector (GC)** | Automatically reclaims heap memory. Uses generations: young, old, and metaspace.     |
| **Young Generation**     | Includes Eden and Survivor spaces; minor GCs happen frequently.                        |
| **Old Generation**       | Stores long-lived objects; collected during major GC.                                  |
| **Metaspace**            | Holds class metadata in Java 8+ (replaces PermGen).                                    |

---

## ✅ Interview Quick Tips

- JVM = runtime engine  
- JRE = JVM + runtime libs  
- JDK = JRE + dev tools  
- GC is non-deterministic  
- JIT helps with speed, Interpreter helps with startup

---

📌 **Pro Tip:** Interviewers often ask about the flow:  
`Compilation (.java → .class) → ClassLoader → Verification → Initialization → Execution → GC`
