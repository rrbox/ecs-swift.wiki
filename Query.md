query に関する情報を少し深めに書いていきます。

Query の特徴

- 関数（システム）の引数に配置して利用します。
- World から条件に則した Entity を引っ張り、システム内で利用する用途で使います。
- Entity の条件は「特定の Component を所有しているか？」です。

>[!NOTE]
>
> This page is under construction

Features of Queries

- Queries are used by placing them as arguments in functions (systems).
- They retrieve Entities from the World based on specific conditions and are used within systems.
- The condition for Entities is whether they "own a specific Component."

---

## Overview

The `Query` class group provides a flexible data query framework for the system. It has the following characteristics:

- Cannot be instantiated directly: The constructor is defined as private.
- Cannot be subclassed: Each class is marked with the final modifier, preventing inheritance.
- Type safety: Generic parameters must conform to the Component protocol.
- Flexible structure: Classes like `Query2` and `Query3` are available for handling multiple generic parameters, supporting up to 10 generic parameters.

## Class Design

### 1. Query Class Structure

```swift
public final class Query<T: Component> {
    private init() {
        // Prevents direct instantiation
    }
}
```

### 2. Structure of Query2 and Beyond

To support multiple generic parameters, classes like `Query2` and `Query3` are provided. This allows queries to handle multiple data types flexibly.

```swift
/// A query for two `Component` types.
public final class Query2<T1: Component, T2: Component> {
    private init() {
        // Prevents direct instantiation
    }
}
```

> [!TIP]
>
> Classes such as Query2 and beyond are auto-generated using Swift Macros. They are not directly defined in the codebase.

## Usage

### Using as Parameters in System Functions

Since `Query` classes cannot be instantiated directly, they are typically instantiated by the system and passed as parameters to functions as shown below:

Example: Using in System Functions

```swift
/// Example: A system function using a query for the `Position` component.
func exampleSystem(query: Query<Position>) {
    // Use the query to perform system logic
}

/// Example: A system function handling up to 10 components.
func exampleSystemWithMore(query: Query10<ComponentA, ComponentB, ComponentC, ComponentD, ComponentE, ComponentF, ComponentG, ComponentH, ComponentI, ComponentJ>) {
    // Supports up to 10 generic parameters
}
```
