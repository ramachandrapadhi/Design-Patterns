
# Design Patterns

## Table of Contents

### Creational Design Patterns
- [Singleton](#singleton)
- [Factory Method](#factory-method)
- [Abstract Factory](#abstract-factory)
- [Builder](#builder)
- [Prototype](#prototype)

### Structural Design Patterns
- [Adapter](#adapter)
- [Bridge](#bridge)

### Behavioral Design Patterns
- [Strategy](#strategy)
- [Observer](#observer)

### SOLID Design Principles
- [SOLID Design Principles](#solid-design-principles)

---

# Creational Design Patterns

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

# SOLID Design Principles

SOLID is a set of five object-oriented design principles that help developers create maintainable, flexible, reusable, and scalable software.

SOLID stands for:

### 1. Single Responsibility Principle (SRP)

**Definition:** A class should have only one responsibility and one reason to change.

**Example:** An Employee class should manage employee information, while a separate class handles employee report generation.

### 2. Open/Closed Principle (OCP)

**Definition:** Software entities should be open for extension but closed for modification.

**Example:** Adding new payment methods without modifying the existing payment processing logic.

### 3. Liskov Substitution Principle (LSP)

**Definition:** Objects of a superclass should be replaceable with objects of its subclasses without affecting the correctness of the application.

**Example:** Any subclass of a base payment processor should work wherever the base payment processor is expected, while preserving its contract.

### 4. Interface Segregation Principle (ISP)

**Definition:** Clients should not be forced to depend on interfaces they do not use.

**Example:** Instead of one large interface for all employees, create separate interfaces for printing, scanning, and faxing.

### 5. Dependency Inversion Principle (DIP)

**Definition:** High-level modules should not depend on low-level modules. Both should depend on abstractions.

**Example:** A payment service should depend on a payment interface rather than directly depending on a specific payment gateway.

**[⬆ Back to Top](#table-of-contents)**
