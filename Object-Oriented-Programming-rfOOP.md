# Object-Oriented Programming (`rfOOP`)

The `rfOOP` Framework is a core pillar of Project Nebula. Its aim is to introduce and integrate object-oriented paradigms into RFO BASIC!, empowering developers to write more modular, reusable, and maintainable code. The goal is to implement OOP concepts in a way that highlights the unique style of Basic as a Language, not to turn everything into an object.  

**Current Status:** Version 2.0 is under active development. The concepts outlined here are based on foundational work (v0.1) and the goals for the current development cycle.

## Core Concepts (Foundational & Planned)

* **Classes & Objects:**
    * **Classes** will serve as blueprints for creating objects, defining a set of properties and behaviors. (Conceptual equivalent to `CREATE_CLASS()` from v0.1, which set up a bundle with predefined keys like "NAME", "INDEX", "TYPE", "CLASS VARIABLES", etc.).
    * **Objects** will be instances of classes, each with its own state. (Conceptual equivalent to `CREATE_OBJECT(class_ref)` from v0.1, which would clone a class structure and initialize object-specific variables).

* **Properties & Attributes:**
    * Objects will encapsulate data through **attributes** (values associated with object properties). (Reflected in v0.1 functions like `ADD_PROPERTY$`, `MODIFY_ATTRIBUTE$`, `GET_ATTRIBUTE$`).
    * Classes may also have **class variables** shared among all instances. (Reflected in "CLASS VARIABLES" and "OBJECT VARIABLES" bundles in v0.1 structures).

* **The `THIS` Context:**
    * A crucial concept will be the **`THIS` context**, referring to the current object or class instance within whose scope operations are being performed. (Managed via the `rfOOP_STACK` in `rfoMM` and accessed with functions like `LOAD_THIS(SELF)`, `THIS()`, `THIS_NAME$()` in v0.1). This allows methods to implicitly act on the correct instance's data.

* **Encapsulation (Planned):**
    * Bundling data (attributes) and methods (functions that operate on the data) within objects. While RFO BASIC! doesn't have native private/public keywords in the C++/Java sense, `rfOOP` will aim to provide conventions and helper functions to manage property visibility (e.g., concepts from v0.1's `ALLOW_PRIVATE`, `MAKE_PRIVATE$`).

* **Inheritance (Future Goal):**
    * The ability for classes to inherit properties and methods from parent classes is a long-term goal to promote code reuse.

* **Event System Integration:**
    * `rfOOP` will likely be tightly integrated with an event system (foundational elements seen in v0.1 `EVENTS` class: `LOG_EVENT$`, `CREATE_TRIGGER$`, `ON_EVENT$`). This allows objects to emit and respond to events, facilitating communication and decoupling components.

## Key Functional Areas (Based on v0.1 Foundations & v2 Goals)

* **Initialization:**
    * Setting up the `rfOOP` environment, likely including its own core class and integration with `rfoMM`. (e.g., `INIT_rfOOP()` in v0.1).
* **Class Definition & Management:**
    * Functions to define new classes, add properties to them, and inspect their structure.
    * *(Example from v0.1: `CREATE_CLASS()`, `ADD_PROPERTY$(class, property$, type$)`)*
* **Object Instantiation & Management:**
    * Functions to create new objects from classes and manage their lifecycle (creation, deletion via `rfoMM`).
    * *(Example from v0.1: `CREATE_OBJECT(class_ref)`)*
* **Attribute Access:**
    * Functions to get and set attribute values on objects.
    * *(Example from v0.1: `GET_ATTRIBUTE$(object, property$)`, `MODIFY_ATTRIBUTE(object, property$, attribute)`)*
* **Variable Management:**
    * Handling class-level and object-level variables.
    * *(Example from v0.1: `GET_VARIABLE(self, var_name$)`, `SET_VARIABLE$(self, var_name$, var_data$)`)*
* **Context (`THIS`) Management:**
    * Functions to set and retrieve the current operational context (the active object or class).
    * *(Example from v0.1: `LOAD_THIS(self)`, `THIS()`, `THIS_NAME$()`)*

As `rfOOP` v2 development progresses, more concrete API details and examples will be added here.
