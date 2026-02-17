Welcome to this **Java Programming Training**.

In this training, we are going to learn how to create computer programs using Java in a very simple and step-by-step way.

We will start from the absolute basics — like what Java is, how it works, how to run a program — and slowly move towards writing our own logic and applications.

You do **not** need any coding experience before starting this training.

By the end of this session, you will be able to:

* Understand how Java programs are created
* Write simple Java code
* Run your own Java programs
* Understand how Java works inside the computer

So let's begin our journey into the world of Java Programming! ✨

---

## 📌 **What is Java?**

Java is an **Object Oriented Programming Language** developed by
Sun Microsystems in 1991.

It was originally called **Oak** by
James Gosling (one of the inventors of Java).

Later, its name was changed to **Java**.

👉 **Java = Purely Object Oriented Programming Language**
This means everything in Java is treated as an *object*.

Real life example:

* Car is an object
* Mobile is an object
* Student is an object

Similarly, in Java, everything is created in the form of objects.

---

## ⭐ **Features of Java**

### 🎯 Mnemonic to remember features:

👉 **"SPOM-PHIS"**
(Smart Programmers Often Make Powerful High-Impact Software)

| Letter | Feature              |
| ------ | -------------------- |
| S      | Simple               |
| P      | Platform Independent |
| O      | Object Oriented      |
| M      | Multithreaded        |
| P      | Portable             |
| H      | High Performance     |
| I      | Interpreted          |
| S      | Secure               |

---

### 1. **Simple**

Java is easy to learn and understand.

Example:

```java
System.out.println("Hello");
```

Just one line to print output.

---

### 2. **Platform Independent**

Java follows:

👉 **Write Once, Run Anywhere (WORA)**

A Java program written on Windows can run on:

* Linux
* MacOS
* Any system

No need to rewrite the code again.

---

### 3. **Object Oriented**

Everything in Java is based on:

* Class
* Object

Example:

```java
class Student {
    int marks;
}
```

---

### 4. **Portable**

Java programs can easily move from one system to another without any changes.

---

### 5. **Secure**

Java does not allow:

* Direct memory access
* Pointer usage

Which makes it safe from viruses.

---

### 6. **Multithreaded**

Java can perform multiple tasks at the same time.

Example:

* Listening to music 🎵
* Downloading file 📥
  At the same time on phone.

---

### 7. **High Performance**

Java uses **JIT Compiler** to increase speed.

---

### 8. **Interpreted**

Java converts code step-by-step while running.

---

## ⚙️ **How Java Works? (Simple Flow)**

Java works in 3 steps:

1️⃣ You write Java code
2️⃣ Compiler converts it into Bytecode
3️⃣ JVM runs the Bytecode

Flow:

```
.java file → Compiler → .class file → JVM → Output
```

---

## ▶️ **How to Run a Java Program**

---

### 🌐 Online IDEs (No Installation)

You can run Java online here:

* [https://www.jdoodle.com](https://www.jdoodle.com)
* [https://www.programiz.com/java-programming/online-compiler](https://www.programiz.com/java-programming/online-compiler)
* [https://www.onlinegdb.com/online_java_compiler](https://www.onlinegdb.com/online_java_compiler)

---

### 💻 Install Java in VS Code (Offline)

#### Step 1: Install JDK

Download from:
[https://www.oracle.com/java/technologies/javase-downloads.html](https://www.oracle.com/java/technologies/javase-downloads.html)

---

#### Step 2: Install VS Code

[https://code.visualstudio.com/](https://code.visualstudio.com/)

---

#### Step 3: Install Extension in VS Code

Install:
👉 **Extension Pack for Java**

---

#### Step 4: Check Installation

Open terminal and type:

```
java -version
javac -version
```

---

## 📁 Directory Structure of Java Program

When you compile:

```
Hello.java → javac Hello.java → Hello.class
```

* `.java` = Source Code File
* `.class` = Bytecode File

---

## 👨‍👩‍👧‍👦 Java Family (JDK, JRE, JVM, JIT)

### 🔹 JDK (Java Development Kit)

* Used to develop Java programs
* Contains:

  * JRE
  * Compiler (javac)

### 🔹 JRE (Java Runtime Environment)

* Provides environment to run Java programs
* Contains JVM + Libraries

### 🔹 JVM (Java Virtual Machine)

* Runs Java program
* Converts Bytecode into Machine Code

### 🔹 JIT (Just In Time Compiler)

* Converts Bytecode into Machine Code quickly
* Improves performance

---

## 🔄 Is Java Compiled or Interpreted?

👉 Java is **Both**

| Step                    | Type        |
| ----------------------- | ----------- |
| Source Code → Bytecode  | Compiled    |
| Bytecode → Machine Code | Interpreted |

So Java is:
✅ Compiled
✅ Interpreted

---

## 🔬 Detailed Working of Java

1. Programmer writes code in `.java` file
2. Java Compiler (`javac`) converts it into Bytecode
3. Bytecode is stored in `.class` file
4. JVM loads the class file
5. JIT converts Bytecode into Machine Code
6. CPU executes the Machine Code
7. Output is displayed

### Compilation Process (Detailed)

The compilation process in Java involves several steps that transform human-readable source code into machine-executable instructions. Here's a detailed breakdown:

#### Step 1: Writing the Source Code

- You write Java code in a `.java` file using a text editor or an Integrated Development Environment (IDE).
- Example:
  ```java
  // Car.java
  public class Car {
          public static void main(String[] args) {
                  System.out.println("Car is running");
          }
  }
  ```

#### Step 2: Compilation

- The Java compiler (`javac`) translates the `.java` file into a `.class` file containing **bytecode**.
- Bytecode is a platform-independent, intermediate representation of the program.
- Command:
  ```bash
  javac Car.java
  ```
- Output:
  - A `Car.class` file is generated in the same directory.

#### Step 3: Class Loading

- The **ClassLoader** loads the `.class` file into memory.
- It verifies the bytecode for security and correctness using the **Bytecode Verifier**.

#### Step 4: Bytecode Interpretation

- The **JVM (Java Virtual Machine)** reads the bytecode and interprets it into native machine code.
- The JVM uses the **Just-In-Time (JIT) Compiler** to optimize frequently executed code by converting it into native code for faster execution.

#### Step 5: Execution

- The JVM executes the native machine code on the host system.
- Execution starts from the `main()` method.

---

### What Happens Internally?

1. **Source Code to Bytecode:**

   - The Java compiler checks for syntax errors.
   - If the code is valid, it generates a `.class` file containing bytecode.

2. **Bytecode Verification:**

   - The Bytecode Verifier ensures the bytecode adheres to Java's security and integrity rules.
   - It prevents malicious code from accessing unauthorized memory or performing illegal operations.

3. **Class Loading:**

   - The ClassLoader loads required classes dynamically during runtime.
   - It follows a delegation model:
     - **Bootstrap ClassLoader**: Loads core Java classes (e.g., `java.lang`).
     - **Extension ClassLoader**: Loads classes from the `ext` directory.
     - **Application ClassLoader**: Loads classes from the application's classpath.

4. **Execution by JVM:**
   - The JVM interprets bytecode or compiles it into native code using the JIT Compiler.
   - Native code is executed directly by the CPU.

---

### Analogy for Better Understanding

- **Source Code**: Writing a recipe in your language.
- **Compilation**: Translating the recipe into a universal format (bytecode).
- **Class Loading**: Loading the recipe into a kitchen.
- **Execution**: Cooking the dish using the recipe.

---

### Tools Involved in Compilation

| Tool    | Purpose                                      |
| ------- | -------------------------------------------- |
| `javac` | Compiles `.java` files into `.class` files.  |
| `java`  | Executes the `.class` file using the JVM.    |
| JIT     | Optimizes bytecode into native machine code. |

> The entire process ensures that Java programs are platform-independent and secure while maintaining high performance.


Got it 👍
I have **removed all video-related talk**, cleaned it up, and converted it into **proper trainer-style notes** for your teaching use — simple English, complete meaning preserved.

---

## 📌 Understanding the Basic Structure (Anatomy) of a Java Program

Now that we have installed the required tools to run Java programs (like JDK and IDE), let us understand the Java program that we created earlier.

Many beginners face difficulty in understanding concepts like:

* Packages
* Functions
* Classes
* Objects

So let us understand all these using simple explanations and real-life examples.

---

## 🧱 Basic Structure of a Java Program

Here is **one complete basic Java Program Structure** which includes:

* Documentation Comment
* Single Line Comment
* Multi-line Comment
* Package
* Class
* Main Method
* Print Statement

---

## 📄 Complete Java Program Structure

```java
/**
 * This is a Documentation Comment
 * Program Name : BasicStructure
 * Description  : Demonstrates the basic structure of a Java program
 * Author       : Trainer
 */

package urbancompany.homemaintainance;   // Package Declaration

// This is a Single Line Comment

/*
   This is a Multi-line Comment
   It can be used to write notes
   about the program logic
*/

public class BasicStructure   // Class Declaration (PascalCase)
{
    public static void main(String[] args)   // Main Method
    {
        // Print Statement
        System.out.println("Hello, Welcome to Java!");
    }
}
```
Perfect 👍
Now let us **explain each part of the Java Program Structure** in the same simple way as our earlier notes.

---

## 📄 Java Program Structure (Explanation)

---

### 🔹 1. Documentation Comment

```java
/**
 * This is a Documentation Comment
 * Program Name : BasicStructure
 * Description  : Demonstrates the basic structure of a Java program
 * Author       : Trainer
 */
```

This is called a **Documentation Comment**.

It is used to:

* Describe the program
* Mention the author name
* Explain what the program does
* Provide important program details (ex:- details to install something before running the program)

This type of comment is mainly used for creating program documentation.

Java compiler **ignores this section** while running the program.

---

### 🔹 2. Single Line Comment

```java
// This is a Single Line Comment
```

A **single line comment** is used to write short notes in the program.

It starts with:

```java
//
```

Anything written after `//` in that line will be ignored by Java compiler.

Used for:

* Explaining code logic
* Writing reminders
* Making code readable

---

### 🔹 3. Multi-line Comment

```java
/*
   This is a Multi-line Comment
   It can be used to write notes
   about the program logic
*/
```

A **multi-line comment** is used to write long descriptions.

It starts with:

```java
/*
```

And ends with:

```java
*/
```

Java compiler ignores everything written inside it.

---

### 4. Package

Example:

```java
package urbancompany.homemaintainance;
```

A **package** is used to group related classes and functions together.

It helps in:

* Organizing the code properly
* Avoiding name conflicts
* Managing large projects easily

Real-life Example:
If a company(urban company) is offering multiple services, they can use different packages for each service to keep the code separate and organized.

---

### 5. Class

Example:

```java
class BasicStructure {
}
```

A **class** is a collection of similar types of functions (methods).

It acts as a **template or blueprint** for creating objects.

Real-life Example:
Think of a form that contains ElectricianData :

* Name
* Address
* Phone Number
* Age
* ID No.

When someone fills this form, it becomes an actual record.

Here:

* Form = Class
* Filled Form = Object

---

### 6. ⚙️ Function (Method)

Example:

```java
public static void main(String[] args)
```

A **function** is a block of code that performs a specific task.

Example:
If you create a function to add two numbers, you can use that function again and again whenever needed.

So basically:
👉 A function groups similar code together to perform a task.

Real-life Example:
Think of a electrician.

Whenever there is an electricity related problem, you call the electrician and he fixes it.

Similarly, whenever a specific task needs to be done in a program, a function is called.

---

### 7. ▶️ Main Function

In every Java program, there must be one default function called:

```java
public static void main(String[] args)
```

This is the **starting point of program execution**.

Whatever code is written inside this function will be executed first when the program runs.

---

#### 🧩 Breaking Down:

##### 1. `public`

It is an **access modifier**.

It means:
The method can be accessed from anywhere in the program.

---

##### 2. `static`

It allows the function to run **without creating an object of the class**.

Normally, to use a class function, we must create its object.

But if a function is declared static, we can run it directly.

---

##### 3. `void`

void is a returntype, 
It tells that:
This function does **not return any value** after execution.

Meaning:
Nothing will come back after the function finishes its work.

---

##### 4. `main`

It is the name of the function from where the program starts execution.

---

##### 5. `String[] args`

It is used to take inputs from the command line.

We will study this in detail later.

---


### 🔹 8. Program Code

```java
System.out.println("Hello, Welcome to Java!");
```

This line is used to display output on the screen.

Here:

* `System` → Built-in class
* `out` → Output stream (contains funcs related to output)
* `println()` → Prints the message and moves to next line (`print()` is used for printing in the same line)



## 📝 Naming Conventions in Java

In Java, identifiers like:

* Class names
* Function names
* Variable names
* Package names (all Lowercase)

**Cannot contain spaces**

So we use naming conventions.

---

#### 🔹 Pascal Case (Used for Classes)

Rules:

* First letter of each word is capital
* No spaces

Example:

```
MyNameIsJava
HouseholdRepair
AddTwoNumbers
```

---

#### 🔹 camelCase (Used for Functions)

Rules:

* First letter is small
* First letter of every next word is capital

Example:

```
addTwoNumbers
calculateMarks
printStudentDetails
```

---

So:

* Classes → PascalCase
* Functions → camelCase

---