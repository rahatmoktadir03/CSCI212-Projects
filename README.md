# CSCI 212 Projects

A collection of Java projects for CSCI 212. The projects progress from basic Swing dialogs to a letter-based puzzle game, linked-list implementations, file menus, and word-frequency analysis.

## Projects

| Project | Description |
| --- | --- |
| [`Project0`](Project0) | Uses Swing dialogs to count uppercase and lowercase `E` characters in sentences entered by the user. |
| [`Project1`](Project1) | Implements the letter-based puzzle with a Swing GUI and reads puzzle data and solutions from `P1input.txt`. |
| [`Project2`](Project2) | Extends the puzzle project with custom unsorted and sorted linked-list implementations for `Word` objects. |
| [`Project3`](Project3) | Adds file open/quit menus and custom word validation to the puzzle application. |
| [`Project4`](Project4) | Opens a text file through Swing and prints each word and its frequency in alphabetical order. |

## Requirements

- Java Development Kit (JDK) 8 or newer
- A graphical desktop environment for Swing dialogs and windows
- IntelliJ IDEA or the Java command-line tools

## Running a Project

Run commands from the repository root. These projects use separate source directories and do not require Maven or Gradle.

### Project 0

```bash
cd Project0
javac Project0.java
java Project0
```

### Project 1

```bash
cd Project1
javac -d build src/main/*.java
java -cp build main.Project1
```

### Project 2

```bash
cd Project2
javac -d build src/*.java
java -cp build Project2
```

### Project 3

```bash
cd Project3
javac -d build src/*.java
java -cp build Project3
```

### Project 4

```bash
cd Project4
javac -d build src/*.java
java -cp build Project4
```

Project 1 uses `P1input.txt` and Projects 2 and 3 use `P1input.txt` and `Words.txt`. Project 4 opens a file with a `JFileChooser`, so no command-line file argument is required.

## Project Structure

```text
CSCI212-Projects/
├── Project0/
├── Project1/
│   ├── src/main/
│   └── P1input.txt
├── Project2/
│   ├── src/
│   ├── P1input.txt
│   └── Words.txt
├── Project3/
│   ├── src/
│   ├── P1input.txt
│   └── Words.txt
└── Project4/
    └── src/
```

The repository also includes IntelliJ project files and previously compiled `.class`/`.jar` artifacts. Source code is maintained under each project's `src` directory.
