
# ☕ JVM Internals


# ☕ JVM Internals - Summarized View

This document provides a concise overview of key JVM components for quick review.

---

## 🧠 Key JVM Concepts

| **Component** | **Description** |
|--------------------------|--------------------------------------------------------------------------|
| **JVM Architecture** | The overall structure comprising Class Loading, Runtime Data Areas, and Execution Engine. |
| **Class Loading Subsystem**| Responsible for loading, linking (verification, preparation, resolution), and initializing `.class` files. |
| **Loading** | Reads `.class` files from disk into memory.                              |
| **Linking** | Connects loaded classes: Verifies bytecode, prepares static memory, resolves symbolic references. |
| **Verification** | Ensures bytecode adherence to JVM specifications and safety.             |
| **Preparation** | Allocates memory for static variables and initializes them to default values. |
| **Resolution** | Replaces symbolic references with direct memory addresses.                 |
| **Initialization** | Executes static blocks and assigns initial values to static variables.     |
| **Runtime Data Areas** | Memory areas used by the JVM during execution (Method Area, Heap, Stacks, PC Registers). |
| **Method Area** | Stores class-level data: metadata, static fields, and constant pool.     |
| **Heap** | Where all objects and arrays are allocated; managed by the Garbage Collector. |
| **Java Stack** | Per-thread stacks holding method frames, local variables, and operand stacks. |
| **PC Register** | Stores the address of the currently executing JVM instruction for each thread. |
| **Native Method Stack** | Supports native (non-Java) method calls invoked via JNI.                  |
| **Execution Engine** | Executes bytecode using the Interpreter, JIT Compiler, and other optimizations. |
| **Interpreter** | Executes bytecode instruction by instruction.                              |
| **JIT Compiler** | Identifies "hot" (frequently executed) code and compiles it to native machine code for performance. |
| **Inline Caching** | An optimization technique for faster method dispatch by caching target information. |
| **JNI (Java Native Interface)**| Enables Java code to interact with native applications and libraries (e.g., C/C++). |
| **Garbage Collector (GC)**| Automatically reclaims memory from objects no longer in use on the Heap. |
| **Young Generation** | Part of the Heap for new objects (Eden and Survivor spaces). Subject to frequent minor GCs. |
| **Old Generation** | Part of the Heap for long-lived objects that survived many young generation GCs. |
| **Metaspace** | Stores class metadata in Java 8+ (replaced PermGen in earlier Java versions). |

---

## ✅ Interview Quick Tips

* **JVM:** The runtime engine that executes Java bytecode.
* **JRE:** Java Runtime Environment = JVM + Java core class libraries.
* **JDK:** Java Development Kit = JRE + development tools (compiler, debugger, etc.).
* **GC (Garbage Collector):** Automatic memory management; its timing is non-deterministic.
* **Interpreter vs. JIT:** Interpreter provides fast startup, while JIT improves long-term performance by compiling hot code.
* **JVM Flow:** Compilation (`.java` to `.class`) -> ClassLoader -> Verification -> Initialization -> Execution -> GC.



This page is designed for **quick interview prep** with key JVM concepts and a diagram for visual understanding.

---

## 📊 JVM Internals – Mermaid Diagram

```mermaid
graph TD
    A[JVM Architecture] --> B[Class Loading Subsystem]
    B --> B1[Loading - Reads .class files]
    B --> B2[Linking - Verify, Prepare, Resolve]
    B2 --> B2a[Verification - Ensures bytecode safety]
    B2 --> B2b[Preparation - Allocate static memory]
    B2 --> B2c[Resolution - Symbol to memory address]
    B --> B3[Initialization - Runs static initializers]

    A --> C[Runtime Data Areas]
    C --> C1[Method Area - Class metadata]
    C --> C2[Heap - Objects live here]
    C --> C3[Java Stack - Method frames per thread]
    C --> C4[PC Registers - Tracks next instruction]
    C --> C5[Native Method Stack - For native calls]

    A --> D[Execution Engine]
    D --> D1[Interpreter - Executes line-by-line]
    D --> D2[JIT Compiler - Hot code to native]
    D --> D3[Inline Caching - Optimized method calls]

    A --> E[JNI - Calls native libraries]
    A --> F[Garbage Collector]
    F --> F1[Young Gen - Eden and Survivor]
    F --> F2[Old Gen - Long-lived objects]
    F --> F3[Metaspace - Class metadata in Java 8+]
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
