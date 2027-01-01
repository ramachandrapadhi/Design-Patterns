# Design-Patterns
Design Patterns using java

Design Patterns in Software Engineering

A comprehensive guide to Object-Oriented Design Patterns (GoF), including definitions, explanations, and real-world examples.

Design Patterns are reusable solutions to commonly occurring software design problems. They help developers build maintainable, flexible, scalable, and reusable applications.

Table of Contents
Introduction
Introduction
Types of Design Patterns
1. Creational Design Patterns
Singleton
Factory Method
Abstract Factory
Builder
Prototype
2. Structural Design Patterns
Adapter
Bridge
Composite
Decorator
Facade
Flyweight
Proxy
3. Behavioral Design Patterns
Strategy
Observer
Command
Template Method
State
Chain of Responsibility
Iterator
Mediator
Memento
Visitor
Interpreter
Other Sections
Benefits of Design Patterns
References
Introduction

Design Patterns provide standard approaches to solving recurring software design problems.

They are not complete code solutions but reusable templates that can be adapted to different application requirements.

⬆ Back to Table of Contents

Types of Design Patterns

Design Patterns are divided into three major categories:

Category	Purpose	Number of Patterns
Creational	Object creation mechanisms	5
Structural	Object and class composition	7
Behavioral	Object communication and responsibilities	11
Total		23

⬆ Back to Table of Contents

1. Creational Design Patterns

Creational Design Patterns deal with object creation mechanisms. They provide flexibility in creating objects without exposing complex creation logic.

Singleton

Definition: Ensures that a class has only one instance and provides a global access point to that instance.

Example: Database connection manager, application configuration manager.

⬆ Back to Table of Contents

Factory Method

Definition: Defines an interface for creating objects but allows subclasses to decide which class should be instantiated.

Example: Creating different types of notifications such as Email, SMS, and Push notifications.

⬆ Back to Table of Contents

Abstract Factory

Definition: Provides an interface for creating families of related objects without specifying their concrete implementations.

Example: Creating Windows and Mac UI components such as buttons, menus, and checkboxes.

⬆ Back to Table of Contents

Builder

Definition: Separates the construction of a complex object from its representation, allowing the same construction process to create different representations.

Example: Building a computer with different configurations of RAM, storage, and processor.

⬆ Back to Table of Contents

Prototype

Definition: Creates new objects by copying or cloning existing objects instead of creating them from scratch.

Example: Cloning an existing document or game character.

⬆ Back to Table of Contents

2. Structural Design Patterns

Structural Design Patterns explain how classes and objects can be combined to create larger and more flexible structures.

Adapter

Definition: Allows two incompatible interfaces to work together by converting one interface into another.

Example: Connecting a legacy payment service to a modern payment interface.

⬆ Back to Table of Contents

Bridge

Definition: Separates an abstraction from its implementation so both can be developed independently.

Example: Different remote controls working with different types of devices.

⬆ Back to Table of Contents

Composite

Definition: Composes objects into tree structures to represent part-whole hierarchies and allows individual objects and groups to be treated uniformly.

Example: File and folder management systems.

⬆ Back to Table of Contents

Decorator

Definition: Adds additional responsibilities or functionality to an object dynamically without modifying its original class.

Example: Adding extra features to a coffee order, such as milk, sugar, and cream.

⬆ Back to Table of Contents

Facade

Definition: Provides a simplified interface to interact with a complex subsystem.

Example: A home automation system that controls lights, fans, and air conditioning through one interface.

⬆ Back to Table of Contents

Flyweight

Definition: Reduces memory consumption by sharing common data between multiple objects.

Example: Rendering thousands of trees in a game by sharing common tree data.

⬆ Back to Table of Contents

Proxy

Definition: Provides a substitute or placeholder for another object to control access to it.

Example: A virtual proxy that loads large images only when required.

⬆ Back to Table of Contents

3. Behavioral Design Patterns

Behavioral Design Patterns focus on communication between objects and how responsibilities are distributed among them.

Strategy

Definition: Defines a family of algorithms, encapsulates each one, and makes them interchangeable.

Example: Selecting different payment methods such as Credit Card, UPI, and PayPal.

⬆ Back to Table of Contents

Observer

Definition: Defines a one-to-many dependency between objects so that when one object changes its state, all dependent objects are notified.

Example: YouTube subscribers receiving notifications when a channel uploads a video.

⬆ Back to Table of Contents

Command

Definition: Encapsulates a request as an object, allowing requests to be executed, queued, logged, or undone.

Example: Undo and redo operations in a text editor.

⬆ Back to Table of Contents

Template Method

Definition: Defines the skeleton of an algorithm in a base class while allowing subclasses to override specific steps.

Example: Different payment processes following the same overall payment workflow.

⬆ Back to Table of Contents

State

Definition: Allows an object to change its behavior when its internal state changes.

Example: An order having Pending, Shipped, Delivered, and Cancelled states.

⬆ Back to Table of Contents

Chain of Responsibility

Definition: Passes a request through a chain of handlers until one of them handles the request.

Example: Customer support requests moving through different levels of support.

⬆ Back to Table of Contents

Iterator

Definition: Provides a way to access elements of a collection sequentially without exposing its internal representation.

Example: Iterating through a list, array, or collection.

⬆ Back to Table of Contents

Mediator

Definition: Defines an object that encapsulates communication between multiple objects to reduce direct dependencies.

Example: A chat room managing communication between multiple users.

⬆ Back to Table of Contents

Memento

Definition: Captures and stores an object's internal state so it can be restored later without exposing implementation details.

Example: Saving and restoring previous document versions.

⬆ Back to Table of Contents

Visitor

Definition: Allows new operations to be added to an object structure without modifying the classes of those objects.

Example: Performing different operations on elements of an employee hierarchy.

⬆ Back to Table of Contents

Interpreter

Definition: Defines a representation for a language grammar and provides an interpreter to evaluate expressions in that language.

Example: Evaluating mathematical expressions or simple query languages.

⬆ Back to Table of Contents

Benefits of Design Patterns
Reusability: Provides reusable solutions to common software problems.
Maintainability: Makes code easier to understand and maintain.
Scalability: Helps applications grow without unnecessary complexity.
Flexibility: Makes software components easier to extend and modify.
Loose Coupling: Reduces dependencies between classes and objects.
Standardization: Establishes commonly understood solutions among developers.

⬆ Back to Table of Contents

References
Refactoring Guru – Design Patterns
SourceMaking – Design Patterns
Head First Design Patterns – O'Reilly

⬆ Back to Table of Contents

Happy Learning! 🚀

If you find this repository helpful, don't forget to give it a ⭐ Star!
