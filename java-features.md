# Java Features

Java continues to evolve while maintaining a strong focus on backward compatibility. Here are some features that make modern Java applications easier to read, write, and maintain.

## Records

Records provide a compact syntax for classes whose main purpose is to store immutable data.

```java
public record Developer(String name, String language) {
}

Developer developer = new Developer("Safdar", "Java");
System.out.println(developer.name());
```

Records automatically provide constructors, accessors, `equals()`, `hashCode()`, and `toString()` implementations.

## Pattern Matching

Pattern matching reduces boilerplate and makes type checks safer and more expressive.

```java
Object value = "Java";

if (value instanceof String text) {
    System.out.println(text.toUpperCase());
}
```

The variable `text` is available inside the `if` block and is already cast to `String`.

## Switch Expressions

Switch expressions can return values and require less repetitive code than traditional switch statements.

```java
String type = "JAVA";

int days = switch (type) {
    case "JAVA", "KOTLIN", "SCALA" -> 7;
    case "PYTHON", "RUBY" -> 5;
    default -> 0;
};
```

## Sealed Classes

Sealed classes and interfaces restrict which classes or interfaces can extend or implement them.

```java
public sealed interface Shape
        permits Circle, Rectangle {
}

public record Circle(double radius) implements Shape {
}

public record Rectangle(double width, double height) implements Shape {
}
```

This gives the compiler more information and makes all implementations of a domain type explicit.

## Text Blocks

Text blocks simplify the creation of multiline strings.

```java
String json = """
        {
          "language": "Java",
          "typed": true
        }
        """;
```

## Stream API

Streams provide a functional approach for filtering, mapping, sorting, and collecting data.

```java
List<String> languages = List.of("Java", "Kotlin", "Python", "JavaScript");

List<String> javaNames = languages.stream()
        .filter(name -> name.startsWith("J"))
        .sorted()
        .toList();
```

## Local Variable Type Inference

The `var` keyword lets the compiler infer a local variable's type.

```java
var message = "Hello, Java!";
var numbers = List.of(1, 2, 3, 4);
```

Use `var` when it improves readability without hiding important type information.

## Virtual Threads

Virtual threads simplify concurrent programming by providing lightweight threads that make blocking operations easier to scale.

```java
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    executor.submit(() -> System.out.println("Running on a virtual thread"));
}
```

Virtual threads are useful for applications with many concurrent tasks, especially I/O-bound workloads.

## Helpful Resources

- [Java Documentation](https://docs.oracle.com/en/java/)
- [Java Tutorials](https://docs.oracle.com/javase/tutorial/)
- [OpenJDK](https://openjdk.org/)
- [Java on GitHub](https://github.com/openjdk)

[← Back to Home](/)
