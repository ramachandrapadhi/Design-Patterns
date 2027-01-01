
# Design Patterns

## Design Patterns are proven, reusable solutions to commonly occurring software design problems. They provide a standard approach to designing software, making code more maintainable, flexible, scalable, and reusable. They are not ready-made code but templates that can be adapted to solve specific design challenges.

### Creational Design Patterns
- [Singleton](#singleton)
- [Factory Method](#factory-method)
- [Abstract Factory](#abstract-factory)
- [Builder](#builder)
- [Prototype](#prototype)

### Structural Design Patterns
- [Adapter](#adapter)
- [Bridge](#bridge)
- [Composite](#composite)
- [Decorator](#decorator)
- [Facade](#facade)
- [Flyweight](#flyweight)
- [Proxy](#proxy)

### Behavioral Design Patterns
- [Strategy](#strategy)
- [Observer](#observer)
- [Command](#command)
- [Template Method](#template-method)
- [State](#state)
- [Chain of Responsibility](#chain-of-responsibility)
- [Iterator](#iterator)
- [Mediator](#mediator)
- [Memento](#memento)
- [Visitor](#visitor)
- [Interpreter](#interpreter)

### SOLID Design Principles
- [Single Responsibility Principle (SRP)](#single-responsibility-principle-srp)
- [Open/Closed Principle (OCP)](#openclosed-principle-ocp)
- [Liskov Substitution Principle (LSP)](#liskov-substitution-principle-lsp)
- [Interface Segregation Principle (ISP)](#interface-segregation-principle-isp)
- [Dependency Inversion Principle (DIP)](#dependency-inversion-principle-dip)

---

# Creational Design Patterns

Creational Design Patterns deal with object creation mechanisms. They provide flexibility in creating objects without exposing complex creation logic.

## Singleton

**Definition:** Ensures that a class has only one instance and provides a global access point.

**Example:** Database connection manager.

**[⬆ Back to Top](#table-of-contents)**

## Factory Method

**Definition:** Defines an interface for creating objects while allowing subclasses to decide which object to create.

**Example:** Email and SMS notification services.

**[⬆ Back to Top](#table-of-contents)**

## Abstract Factory

**Definition:** Creates families of related objects without specifying their concrete classes.

**Example:** Windows and Mac UI components.

**[⬆ Back to Top](#table-of-contents)**

## Builder

**Definition:** Separates complex object construction from its representation.

**Example:** Computer configuration.

**[⬆ Back to Top](#table-of-contents)**

## Prototype

**Definition:** Creates new objects by cloning existing objects.

**Example:** Cloning documents.

**[⬆ Back to Top](#table-of-contents)**

---

# Structural Design Patterns

Structural Design Patterns explain how classes and objects can be combined to create larger and more flexible structures.

## Adapter

**Definition:** Allows two incompatible interfaces to work together by converting one interface into another.

**Example:** Connecting a legacy payment service to a modern payment interface.

**[⬆ Back to Top](#table-of-contents)**

## Bridge

**Definition:** Separates an abstraction from its implementation so both can be developed independently.

**Example:** Different remote controls working with different types of devices.

**[⬆ Back to Top](#table-of-contents)**

## Composite

**Definition:** Composes objects into tree structures to represent part-whole hierarchies and allows individual objects and groups to be treated uniformly.

**Example:** File and folder management systems.

**[⬆ Back to Top](#table-of-contents)**

## Decorator

**Definition:** Adds additional responsibilities or functionality to an object dynamically without modifying its original class.

**Example:** Adding milk, sugar, and cream to a coffee order.

**[⬆ Back to Top](#table-of-contents)**

## Facade

**Definition:** Provides a simplified interface to interact with a complex subsystem.

**Example:** A home automation system controlling lights, fans, and air conditioning.

**[⬆ Back to Top](#table-of-contents)**

## Flyweight

**Definition:** Reduces memory consumption by sharing common data between multiple objects.

**Example:** Rendering thousands of trees in a game by sharing common tree data.

**[⬆ Back to Top](#table-of-contents)**

## Proxy

**Definition:** Provides a substitute or placeholder for another object to control access to it.

**Example:** A virtual proxy that loads large images only when required.

**[⬆ Back to Top](#table-of-contents)**

---

# Behavioral Design Patterns

Behavioral Design Patterns focus on communication between objects and how responsibilities are distributed among them.

## Strategy

**Definition:** Defines a family of algorithms, encapsulates each one, and makes them interchangeable at runtime.

**Example:** Selecting different payment methods such as Credit Card, UPI, and PayPal.

**[⬆ Back to Top](#table-of-contents)**

## Observer

**Definition:** Defines a one-to-many dependency between objects so that when one object changes its state, all dependent objects are notified.

**Example:** YouTube subscribers receiving notifications when a channel uploads a video.

**[⬆ Back to Top](#table-of-contents)**

## Command

**Definition:** Encapsulates a request as an object, allowing requests to be executed, queued, logged, or undone.

**Example:** Undo and redo operations in a text editor.

**[⬆ Back to Top](#table-of-contents)**

## Template Method

**Definition:** Defines the skeleton of an algorithm in a base class while allowing subclasses to customize specific steps.

**Example:** Different payment processes following the same workflow.

**[⬆ Back to Top](#table-of-contents)**

## State

**Definition:** Allows an object to change its behavior when its internal state changes.

**Example:** An order having Pending, Shipped, Delivered, and Cancelled states.

**[⬆ Back to Top](#table-of-contents)**

## Chain of Responsibility

**Definition:** Passes a request through a chain of handlers until one of them handles the request.

**Example:** Customer support requests moving through different levels of support.

**[⬆ Back to Top](#table-of-contents)**

## Iterator

**Definition:** Provides a way to access elements of a collection sequentially without exposing its internal representation.

**Example:** Iterating through a list, array, or collection.

**[⬆ Back to Top](#table-of-contents)**

## Mediator

**Definition:** Defines an object that encapsulates communication between multiple objects to reduce direct dependencies.

**Example:** A chat room managing communication between multiple users.

**[⬆ Back to Top](#table-of-contents)**

## Memento

**Definition:** Captures and stores an object's internal state so it can be restored later without exposing implementation details.

**Example:** Saving and restoring previous document versions.

**[⬆ Back to Top](#table-of-contents)**

## Visitor

**Definition:** Allows new operations to be added to an object structure without modifying the classes of those objects.

**Example:** Performing different operations on elements of an employee hierarchy.

**[⬆ Back to Top](#table-of-contents)**

## Interpreter

**Definition:** Defines a representation for a language grammar and provides an interpreter to evaluate expressions in that language.

**Example:** Evaluating mathematical expressions or simple query languages.

**[⬆ Back to Top](#table-of-contents)**

---

# SOLID Design Principles

SOLID is a collection of five object-oriented design principles that help developers build maintainable, flexible, reusable, and scalable software.

SOLID stands for:

## Single Responsibility Principle (SRP)

**Definition:** A class should have only one responsibility and one reason to change.

**Example:** An Employee class manages employee information, while a separate class handles employee report generation.

**[⬆ Back to Top](#table-of-contents)**

## Open/Closed Principle (OCP)

**Definition:** Software entities should be open for extension but closed for modification.

**Example:** Adding new payment methods without modifying existing payment processing logic.

**[⬆ Back to Top](#table-of-contents)**

## Liskov Substitution Principle (LSP)

**Definition:** Objects of a superclass should be replaceable with objects of its subclasses without affecting the correctness of the application.

**Example:** Any valid subclass of a payment processor should work wherever the base payment processor is expected.

**[⬆ Back to Top](#table-of-contents)**

## Interface Segregation Principle (ISP)

**Definition:** Clients should not be forced to depend on interfaces they do not use.

**Example:** Instead of one large interface for all employees, create separate interfaces for printing, scanning, and faxing.

**[⬆ Back to Top](#table-of-contents)**

## Dependency Inversion Principle (DIP)

**Definition:** High-level modules should not depend on low-level modules. Both should depend on abstractions.

**Example:** A payment service should depend on a payment interface rather than directly depending on a specific payment gateway.

**[⬆ Back to Top](#table-of-contents)**

---

# References

- [Refactoring Guru - Design Patterns](https://refactoring.guru/design-patterns)
- [SourceMaking - Design Patterns](https://sourcemaking.com/design_patterns)
- [Head First Design Patterns - O'Reilly](https://www.oreilly.com/library/view/head-first-design/0596007124/)

**[⬆ Back to Top](#table-of-contents)**

---

**Happy Learning & Happy Coding!**
