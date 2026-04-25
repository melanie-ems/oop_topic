# Foundations — Point and Polygon Classes in C++

## Overview

This section introduces the basics of object-oriented programming in C++ by building two simple classes:

- **Point** — represents a location in 2D space
- **Polygon** — represents a closed shape made up of `Point` vertices

---

## Point Class

A `Point` stores an x and y coordinate.

### Key concepts covered

- Member variables (data)
- Constructor
- Getter and setter methods
- A method to print the point

### Example usage

```cpp
Point p(3.0, 4.0);
p.print();  // Output: (3, 4)
```

### Files

| File | Description |
|------|-------------|
| `point.h` | Class declaration |
| `point.cpp` | Class implementation |

---

## Polygon Class

A `Polygon` is built from a collection of `Point` objects.

### Key concepts covered

- Storing objects inside another object (composition)
- Using `std::vector` to hold vertices
- A method to calculate the perimeter
- A method to print all vertices

### Example usage

```cpp
Polygon triangle;
triangle.addVertex(Point(0, 0));
triangle.addVertex(Point(4, 0));
triangle.addVertex(Point(0, 3));
triangle.printVertices();
std::cout << "Perimeter: " << triangle.perimeter() << std::endl;
```

### Files

| File | Description |
|------|-------------|
| `polygon.h` | Class declaration |
| `polygon.cpp` | Class implementation |
| `main.cpp` | Driver program |

---

## How to Build

```bash
g++ -o foundations main.cpp point.cpp polygon.cpp
./foundations
```

---

## Notes

> Add your own notes here as you work through the code. What did you find
> confusing? What clicked?
