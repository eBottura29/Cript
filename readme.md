# Cript Language Overview

Cript is a small, dynamically typed programming language with first-class functions and classes.

## Data Types

- `bool`: `true`, `false`
- `num`: double-precision floating point numbers
- `str`: string literals like `"hello"`
- `null`: absence of value

If a variable is declared without a value, it defaults to `null`.

## Statements and Blocks

- Statements end with `;`
- Use `{ ... }` to group multiple statements into a block
- Blocks create scope boundaries

Built-in print statement:

```cript
print "Hello, world!";
```

## Variables

Declare variables with `let`:

```cript
let x = 10;
let y;
```

If you declare a variable without assigning a value, Cript automatically assigns `null`.

After declaration, reassign without `let`:

```cript
y = 20;
```

## Expressions and Operators

### Arithmetic

- `+`, `-`, `*`, `/`, `^`
- Compound assignment: `+=`, `-=`, `*=`, `/=`, `^=`
- Increment/decrement: `++`, `--`
- Unary negation: `-value`

Example:

```cript
let x = 9;
let root = x ^ 0.5;
```

### Comparison and Equality

- `==`, `!=`, `<`, `>`, `<=`, `>=`
- No implicit type conversion for equality

### Logical Operators

- Not: `!`
- And: `&` or `and`
- Or: `|` or `or`

### Precedence

- Operator precedence follows C-style rules
- Use `(...)` to control grouping

## Control Flow

### If / Elif / Else

```cript
if (condition1) {
    // statements
} elif (condition2) {
    // statements
} else {
    // statements
}
```

### While Loop

```cript
while (condition) {
    // statements
}
```

### For Loop

```cript
for (let i = 0; i < 10; i++) {
    // statements
}
```

## Functions

Define functions with `func`:

```cript
func add(a, b) {
    return a + b;
}
```

Call functions with parentheses:

```cript
let result = add(2, 3);
```

If no `return` is executed, the function returns `null`.

Functions are first-class values and can be passed around.

## Closures

Cript supports closures and nested functions. Functions defined inside other functions can capture values from outer scopes.

## Classes and Objects

Define a class:

```cript
class Point {
    init(x, y) {
        this.x = x;
        this.y = y;
    }

    lengthSquared() {
        return this.x * this.x + this.y * this.y;
    }
}
```

Create instances:

```cript
let p = Point(3, 4);
```

Add or update properties:

```cript
p.label = "origin-relative";
```

### Inheritance

```cript
class Animal {
    speak() {
        print "...";
    }
}

class Dog < Animal {
    init(name) {
        this.name = name;
    }

    speak() {
        super.speak();
        print "woof";
    }
}
```

Use `this` for the current instance and `super` for superclass behavior.

## Standard Library (Current)

- `clock()` returns seconds since the program started
- Trigonometric functions such as `sin`, `cos`, `tan`, `cot`, `csc`, `sec`, `asin`, `acos`, `atan`
- In the future: user input functions such as `input` and string manipulation functions

## Simple Example Program

```cript
let pi = 3.14159;

func circumference(radius) {
    return 2 * pi * radius;
}

for (let i = 1; i <= 10; i++) {
    print i;
    print ": ";
    print circumference(i);
    print "\n";
}
```
