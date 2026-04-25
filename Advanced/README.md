# Advanced — Point and Polygon Classes in C++

## Overview

This section builds on the Foundations classes, introducing more advanced C++ and OOP features:

- **Point** — extended with operator overloading and distance calculation
- **Polygon** — extended with area calculation, type checking, and inheritance

---

## Point Class (Advanced)

### Key concepts covered

- Operator overloading (`+`, `-`, `==`, `<<`)
- `const` correctness
- Static methods
- Distance between two points using the Euclidean formula

### Example usage

```cpp
Point a(1.0, 2.0);
Point b(4.0, 6.0);

Point c = a + b;
std::cout << c << std::endl;           // Output: (5, 8)
std::cout << Point::distance(a, b);    // Output: 5
```

### Files

| File | Description |
|------|-------------|
| `point.h` | Class declaration with operator overloads |
| `point.cpp` | Class implementation |

---

## Polygon Class (Advanced)

### Key concepts covered

- Calculating area using the [Shoelace formula](https://en.wikipedia.org/wiki/Shoelace_formula)
- Inheritance — creating `Triangle` and `Rectangle` as derived classes
- Virtual methods and polymorphism
- Copy constructor and assignment operator

### Example usage

```cpp
Polygon poly;
poly.addVertex(Point(0, 0));
poly.addVertex(Point(4, 0));
poly.addVertex(Point(4, 3));
poly.addVertex(Point(0, 3));

std::cout << "Area: "      << poly.area()      << std::endl;  // 12
std::cout << "Perimeter: " << poly.perimeter() << std::endl;  // 14
```

### Inheritance hierarchy

```
Polygon
├── Triangle
└── Rectangle
```

### Files

| File | Description |
|------|-------------|
| `polygon.h` | Base class declaration |
| `polygon.cpp` | Base class implementation |
| `triangle.h` | Derived class |
| `rectangle.h` | Derived class |
| `main.cpp` | Driver program demonstrating polymorphism |

---

## How to Build

```bash
g++ -o advanced main.cpp point.cpp polygon.cpp triangle.cpp rectangle.cpp
./advanced
```

---

## Notes

> Add your own notes here. How does the advanced version differ from the
> Foundations version? What new challenges did the operator overloading or
> inheritance introduce?
