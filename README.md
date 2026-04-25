# OOP Topic – C++ Starter Materials

Starter materials, code, and notes for teaching **Object-Oriented Programming (OOP) with C++** at A-level.

This repository is designed to be used with **GitHub Classroom** and opens straight into a ready-to-code environment via [GitHub Codespaces](https://github.com/features/codespaces) or any editor that supports [Dev Containers](https://containers.dev/).

---

## Getting Started

### Option 1 – GitHub Codespaces (recommended for students)

1. Click the green **Code** button at the top of this repository.
2. Select the **Codespaces** tab.
3. Click **Create codespace on main**.

The environment will build automatically with all required tools pre-installed — no local setup needed.

### Option 2 – Dev Container (VS Code Desktop)

1. Install [Docker Desktop](https://www.docker.com/products/docker-desktop/) and [VS Code](https://code.visualstudio.com/).
2. Install the [Dev Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) in VS Code.
3. Clone this repository and open it in VS Code.
4. When prompted, click **Reopen in Container**.

---

## What's Included

| Tool | Purpose |
|------|---------|
| `g++` (C++17) | Compile C++ source files |
| `cmake` / `make` | Build system support |
| `gdb` | Debugging |
| C/C++ IntelliSense | Code completion and navigation |
| Code Runner | Run a single `.cpp` file with one click |

---

## Running a Single File

With **Code Runner** installed you can run any `.cpp` file by pressing <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>N</kbd> (or <kbd>⌃</kbd><kbd>⌥</kbd><kbd>N</kbd> on macOS).

To compile and run manually from the terminal:

```bash
g++ -std=c++17 -Wall -g MyClass.cpp -o MyClass && ./MyClass
```

---

## Topics Covered

- Classes and objects
- Constructors and destructors
- Encapsulation (public / private / protected)
- Inheritance and polymorphism
- Virtual functions and abstract classes
- Operator overloading
- Templates (introduction)