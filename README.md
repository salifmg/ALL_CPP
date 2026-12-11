<h1 align="center">
  C++ MODULES
</h1>

A collection of 10 modules designed to introduce Object-Oriented Programming in C++. \
This 42 project progressively covers fundamental concepts of modern C++, from basics to advanced topics like templates and STL, while adhering to the C++98 standard.

## Usage

### Requirements
* C++ compiler (compatible with C++98)
* make

### Instructions

**1. Compiling**
```bash
$ git clone https://github.com/salifmg/ALL_CPP.git
$ cd ALL_CPP/cpp0X/ex0X
$ make
```

**2. Running**
```bash
$ ./[executable_name]
```

---

## Modules Overview

### Module Structure
| Module | Concepts | Exercises |
|--------|----------|-----------|
| **CPP00** | Namespaces, classes, member functions, stdio streams | Megaphone, PhoneBook, Account |
| **CPP01** | Memory allocation, pointers to members, references | BraiiiiiiinnnzzzZ, Moar brainz!, HI THIS IS BRAIN, Unnecessary violence, Sed is for losers, Harl |
| **CPP02** | Ad-hoc polymorphism, operator overloading, Orthodox Canonical Form | My First Orthodox Class, Fixed-point numbers, BSP |
| **CPP03** | Inheritance | ClapTrap, ScavTrap, FragTrap, DiamondTrap |
| **CPP04** | Subtype polymorphism, abstract classes, interfaces | Polymorphism, I don't want to set the world on fire, Abstract class, Interface & recap |
| **CPP05** | Repetition and Exceptions | Bureaucrat, Form up maggots!, No you need form 28B..., At least this beats coffee-making |
| **CPP06** | C++ casts | Scalar conversion, Serialization, Identify real type |
| **CPP07** | C++ templates | Start with a few functions, Iter, Array |
| **CPP08** | Templated containers, iterators, algorithms | Easy find, Span, Mutated abomination |
| **CPP09** | STL | Bitcoin Exchange, RPN, PmergeMe |

---

## Rules and Restrictions

* **C++98 standard** mandatory
* Compilation flags: `c++ -Wall -Wextra -Werror -std=c++98`
* One Makefile per exercise
* Memory leak management required
* Forbidden:
  * `using namespace <ns_name>` and `friend` keywords
  * C functions (`*printf()`, `*alloc()`, `free()`)
  * STL before Module 08
  * Boost libraries

---

## Key Concepts

### Learning Progression
* **C++ Basics**: Transition from C to C++ with classes and namespaces
* **Memory Management**: Dynamic allocation, RAII, references vs pointers
* **Core OOP**: Orthodox Canonical Form, constructors, destructors
* **Inheritance**: Single, multiple, and diamond problem
* **Polymorphism**: Virtual functions, abstract classes, interfaces
* **Error Handling**: Custom exceptions
* **Type Casting**: static_cast, dynamic_cast, const_cast, reinterpret_cast
* **Generic Programming**: Function and class templates
* **STL**: Containers, iterators, algorithms

### Orthodox Canonical Form
From Module 02 onwards, all classes must implement:
```cpp
class ClassName {
    public:
        ClassName();                                 // Default constructor
        ClassName(const ClassName& src);             // Copy constructor
        ClassName& operator=(const ClassName& rhs);  // Copy assignment operator
        ~ClassName();                                // Destructor
};
```
