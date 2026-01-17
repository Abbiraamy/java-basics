# Java Basics – Installation to Execution

This repository explains the basic steps to install Java, configure environment variables, and run a simple Java program using the command line.

---

## 1. Download and Install OpenJDK
- Download OpenJDK from the official website: https://jdk.java.net/
- Install the JDK based on your operating system.
- Set the `JAVA_HOME` environment variable to the JDK installation path.
- Add `JAVA_HOME/bin` to the system `PATH`.

---

## 2. Verify Java Installation
Run the following commands in the terminal:

```bash
java -version
javac -version
```

These commands confirm that Java Runtime and Compiler are installed correctly.

---

## 3. Create Project Directory Structure
Create folders manually to understand Java project structure:

```bash
mkdir JavaBasics
cd JavaBasics
mkdir src bin
```

- `src` → Java source files  
- `bin` → Compiled `.class` files  

---

## 4. Write a Simple Java Program
Create a Java file inside the `src` folder:

```bash
nano src/HelloWorld.java
```

```java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, Java World!");
    }
}
```

---

## 5. Compile the Java Program
Compile the source code using `javac`:

```bash
javac -d bin src/HelloWorld.java
```

This command generates a `.class` file in the `bin` directory.

---

## 6. Run the Java Program
Execute the compiled program:

```bash
java -cp bin HelloWorld
```

Output will be displayed in the terminal.

---

## 7. Command Line Arguments
Modify the program to accept command-line arguments:

```java
public class HelloWorld {
    public static void main(String[] args) {
        if (args.length > 0) {
            System.out.println("Hello " + args[0]);
        } else {
            System.out.println("Hello, Java World!");
        }
    }
}
```

Run with argument:

```bash
java -cp bin HelloWorld Abhi
```

---

## 8. Comments and Formatting
- Use `//` for single-line comments
- Use `/* */` for multi-line comments
- Follow proper indentation and naming conventions

```java
// Main class
public class HelloWorld {
    /* Program entry point */
    public static void main(String[] args) {
        System.out.println("Clean and readable Java code");
    }
}
```

---

## Conclusion
This project demonstrates the complete Java workflow including installation, compilation, execution, and basic coding standards.
