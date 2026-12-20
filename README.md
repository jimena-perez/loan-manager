# Loan Manager

Java desktop application for tracking items lent to other people. The interface is in Spanish.

## Features

- Manage people, items, types, and categories
- Create loans, add items, and register returns
- Set one-time or recurring loan alerts
- Generate reports by person, item, category, and type
- Save data to local text files

## Tech stack

Java · Swing

## Getting started

Requires JDK 8 or later.

```bash
git clone https://github.com/jimena-perez/loan-manager.git
cd loan-manager/ControlPrestamos

javac -encoding UTF-8 -d out -sourcepath src src/prueba/Principal.java
java -cp out prueba.Principal
```

Run it from the `ControlPrestamos` folder so the app can find its `datos` directory.

## Project structure

```text
ControlPrestamos/src/
├── modelo/    Domain classes
├── control/   Application logic
├── vista/     Swing windows
├── Datos/     File persistence
└── prueba/    Entry point
```
