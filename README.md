# VoteCIN — Voting Management System

**VoteCIN** is a modular voting management system developed in **C++**, with emphasis on **Object-Oriented Programming (OOP)** and **layered software architecture**.

The project provides a didactic and flexible terminal-based solution for managing voting processes, allowing administrators to create, configure, open and close voting sessions, while users can register their votes in a simple and organized way.

VoteCIN was developed to apply software architecture and OOP concepts in a practical context. The system simulates a voting environment where an administrator manages the voting process and users participate through a terminal interface.

The application runs entirely in the **terminal**, prioritizing interface clarity, modularity and code organization.

---

## System Objectives

* Manage generic voting processes, such as internal elections or surveys.
* Allow administrators to configure, start and close voting sessions.
* Apply concepts such as **layered architecture**, **abstraction**, **encapsulation**, **inheritance** and **polymorphism** in a real project.
* Serve as a foundation for studying and experimenting with OOP and software architecture in C++.

---

## Project Organization

The code is structured using a **layered architecture**, separating responsibilities between the user interface, core logic, data handling and models.

This separation improves readability, maintainability and code reuse.

```txt
├── include/         # Public header files for each module
│   ├── core/        # VotingManager, BallotBox, Report
│   ├── data/        # DataManager
│   ├── models/      # Voter, Option, Vote, Participant
│   └── ui/          # Screens and utilities
│
├── src/             # C++ implementations
│   ├── core/
│   ├── data/
│   ├── models/
│   └── ui/
│
├── resources/       # Voting templates and text files
├── main.cpp         # Application entry point
├── CMakeLists.txt   # CMake build configuration
└── .gitignore
```

Each layer has a clear responsibility:

* **UI:** handles all user interaction through the terminal.
* **Core:** implements the business rules, including vote management, reports and session control.
* **Data:** handles file reading and writing, centralizing data access.
* **Models:** defines the basic entities used throughout the system.

---

## OOP and Design Concepts Applied

* **Abstraction:** base classes such as `Screen` and `Participant` define shared behavior for derived classes.
* **Encapsulation:** class attributes are kept private and accessed through controlled methods.
* **Inheritance:** `Voter` extends `Participant`, and specific screens derive from `Screen`.
* **Polymorphism:** the main program handles generic `Screen` pointers, enabling dynamic transitions between states.
* **Layered Architecture:** separates interface, business logic, data handling and models.
* **State Pattern:** screen navigation is treated as a state-based flow.

---

## Technical Highlights

* C++17
* Object-Oriented Programming
* Layered Architecture
* CMake build system
* File-based data handling
* Terminal-based user interface
* State-based screen navigation

---

## Build and Run

### Requirements

* C++17 compatible compiler, such as `g++`, `clang++` or equivalent.
* CMake 3.16 or higher.

### Running with VS Code or terminal

```bash
# Clone the repository
git clone https://github.com/henriqesl/VoteCin.git
cd VoteCin

# Create and enter the build directory
mkdir build && cd build

# Generate build files
cmake ..

# Build the project
cmake --build .

# Run the application
./VoteCinTerminal
```

On Windows, the executable may be:

```bash
.\VoteCinTerminal.exe
```

### Running with CLion

Open the project folder in CLion and reload the `CMakeLists.txt` file.

CLion should automatically configure the build directory. After that, build and run the project using the IDE controls.

---

## What I Learned

* How to structure a medium-sized C++ project.
* How to apply object-oriented programming concepts in a practical system.
* How to organize code using headers, source files and CMake.
* How to separate responsibilities between interface, logic, data and models.
* How to model a real-world process through software.

---

## Developers

<div align="center">

<table>
  <tr>
    <td align="center">
      <a href="https://github.com/henriqesl" target="_blank">
        <img src="https://avatars.githubusercontent.com/u/163488602?v=4" width="100px" style="border-radius:10px;"><br/>
        <b>Henrique Lima</b>
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/mateus-martinsz" target="_blank">
        <img src="https://avatars.githubusercontent.com/u/239432605?v=4" width="100px" style="border-radius:10px;"><br/>
        <b>Mateus Martins</b>
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/robsonlcj" target="_blank">
        <img src="https://avatars.githubusercontent.com/u/224187651?v=4" width="100px" style="border-radius:10px;"><br/>
        <b>Robson Landim</b>
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/mateuzera" target="_blank">
        <img src="https://avatars.githubusercontent.com/u/235200827?v=4" width="100px" style="border-radius:10px;"><br/>
        <b>Mateus Barbosa</b>
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/Irafael4732" target="_blank">
        <img src="https://avatars.githubusercontent.com/u/83982005?v=4" width="100px" style="border-radius:10px;"><br/>
        <b>Igor Rafael</b>
      </a>
    </td>
  </tr>
</table>

</div>
