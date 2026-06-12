# 📚 Advanced Enterprise Java - Study Guide
## Lab Assessment + VIVA: 13/06/2026

---

## 📋 Table of Contents
1. **OOP Four Pillars**
2. **Collections Framework**
3. **Socket Programming**
4. **File Handling**
5. **Practice Questions for VIVA**
6. **Key Concepts Summary**

---

## 1️⃣ OOP FOUR PILLARS

### **A. ENCAPSULATION** 🔐
**Definition:** Bundling data (variables) and methods (functions) into a single unit (class) and hiding internal details from the outside world.

**Key Points:**
- Use **private** and **public** access modifiers
- Provide **getter** and **setter** methods for data access
- Protects data integrity

**Example from Repository:**
```java
public class Car {
    private String brandName;    // Private data (hidden)
    private int speed;
    private boolean isManual;
    
    // Public getter method
    public String getBrandName() {
        return brandName;
    }
    
    // Public setter method
    public void setBrandName(String name) {
        this.brandName = name;
    }
}
```

---

### **B. INHERITANCE** 🌳
**Definition:** A class inherits properties and methods from another class (Parent-Child relationship).

**Key Points:**
- **Parent Class (Superclass):** Contains reusable code
- **Child Class (Subclass):** Inherits and extends parent functionality
- Use **extends** keyword
- Single inheritance (unlike multiple inheritance)

**Example from Repository:**
```java
// Parent Class
public class Game {
    public void jump() {
        System.out.println("Jumping!");
    }
}

// Child Class
public class Character extends Game {
    @Override
    public void jump() {
        System.out.println("Jumping over the obstacle!");
    }
}
```

**Benefits:**
- Code reusability
- Establishes hierarchical relationships
- Reduces code duplication

---

### **C. POLYMORPHISM** 🎭
**Definition:** "Many forms" - Same method name with different behaviors/implementations.

#### **1. Compile-time Polymorphism (Method Overloading)**
Same method name, **different parameters**

**Example from Repository:**
```java
public class Car {
    // Method 1: Single parameter
    void Start(String name) {
        System.out.println("Starting...... " + name);
    }
    
    // Method 2: Multiple parameters
    void Start(String name, int speed) {
        System.out.println("Starting...... " + name + speed);
    }
}
```

**Rules for Method Overloading:**
- Different number of parameters
- Different parameter types
- Different parameter order

#### **2. Runtime Polymorphism (Method Overriding)**
Child class overrides parent class method

**Example from Repository:**
```java
public class Character extends Game implements Speed {
    @Override
    public void jump() {
        System.out.println("Jumping over the obstacle!");
    }
}
```

---

### **D. ABSTRACTION** 🎯
**Definition:** Hiding complex implementation details and showing only essential features.

**Methods to Achieve Abstraction:**
1. **Abstract Classes** - Cannot be instantiated
2. **Interfaces** - Complete abstraction

**Example from Repository:**
```java
// Interface - Complete Abstraction
interface Subway {
    void left();
    void right();
    default void run() {
        System.out.println("Running!");
    }
}

// Implementing Interface
class Character implements Subway {
    @Override
    public void left() {
        System.out.println("Turning left");
    }
    
    @Override
    public void right() {
        System.out.println("Turning right");
    }
}
```

**Interface vs Abstract Class:**
| Feature | Interface | Abstract Class |
|---------|-----------|----------------|
| Instantiation | Cannot | Cannot |
| Variables | Static final | Any type |
| Methods | Abstract (mostly) | Can have concrete methods |
| Inheritance | Multiple | Single |
| Keyword | implements | extends |

---

### **Constructor Overloading** 
Demonstrates **Polymorphism** with constructors

**Example from Repository:**
```java
public class NewCar {
    String brandName;
    int speed;
    
    // Default Constructor (No parameters)
    NewCar() {
        brandName = "";
        speed = 0;
    }
    
    // Parameterized Constructor 1
    NewCar(String name) {
        this.brandName = name;
    }
    
    // Parameterized Constructor 2
    NewCar(String name, int speed) {
        this.brandName = name;
        this.speed = speed;
    }
    
    public static void main(String[] args) {
        NewCar c1 = new NewCar();              // Default
        NewCar c2 = new NewCar("BMW");         // Overloaded 1
        NewCar c3 = new NewCar("Tesla", 120);  // Overloaded 2
    }
}
```

---

## 2️⃣ COLLECTIONS FRAMEWORK

### **Overview**
Collections are used to store, retrieve, and manipulate groups of objects efficiently.

### **Collection Hierarchy:**
```
Collection (Interface)
├── List (Ordered, Duplicates Allowed)
│   ├── ArrayList
│   ├── LinkedList
│   └── Vector
├── Set (Unordered, No Duplicates)
│   ├── HashSet
│   ├── TreeSet
│   └── LinkedHashSet
└── Queue (FIFO)
    ├── LinkedList
    └── PriorityQueue

Map (Key-Value pairs)
├── HashMap
├── TreeMap
└── LinkedHashMap
```

---

### **A. LIST** 📝
**Characteristics:**
- **Ordered** collection (maintains insertion order)
- **Duplicates** allowed
- **Index-based** access

**Implementation:** ArrayList

**Example from Repository:**
```java
List<String> list = new ArrayList<>();
list.add("Banana");
list.add("Apple");
list.remove("Banana");
list.size();          // Returns 1
list.contains("Apple"); // Returns true
list.clear();         // Removes all elements
```

**Common Methods:**
```
add(E element)           - Add element
remove(int index)        - Remove by index
get(int index)          - Get element at index
size()                  - Get collection size
contains(Object o)      - Check if element exists
isEmpty()               - Check if empty
clear()                 - Remove all elements
```

---

### **B. SET** 🎲
**Characteristics:**
- **Unordered** collection
- **No duplicates** allowed
- No index-based access

**Implementation:** HashSet

**Example from Repository:**
```java
Set<String> set = new HashSet<>();
set.add("Cat");
set.add("Dog");
set.add("Cat");  // Won't be added (duplicate)
set.size();      // Returns 2
set.remove("Cat");
set.contains("Dog"); // Returns true
```

**Use Cases:**
- Storing unique elements
- Removing duplicates from a collection

---

### **C. QUEUE** 📏
**Characteristics:**
- **FIFO** (First In First Out) principle
- Insertion at rear, deletion from front

**Implementation:** LinkedList

**Example from Repository:**
```java
Queue<String> queue = new LinkedList<>();
queue.add("First");
queue.add("Second");
queue.remove();  // Removes "First"
queue.peek();    // Views first element
```

**Use Cases:**
- Job scheduling
- Message queuing
- Task management

---

### **D. MAP** 🗺️
**Characteristics:**
- **Key-Value** pairs
- Keys are unique
- Values can be duplicate

**Implementation:** HashMap

**Example from Repository:**
```java
Map<Integer, String> map = new HashMap<>();
map.put(3, "One");
map.put(2, "Two");
map.containsKey(1);    // Returns false
map.get(3);            // Returns "One"
map.remove(2);
map.size();            // Returns 1
```

**Common Methods:**
```
put(K key, V value)    - Add key-value pair
get(Object key)        - Retrieve value by key
remove(Object key)     - Remove by key
containsKey(Object k)  - Check if key exists
size()                 - Get map size
clear()                - Remove all entries
entrySet()             - Get all key-value pairs
```

**Iterating through Map:**
```java
for (Map.Entry<Integer, Integer> entry : studentMarks.entrySet()) {
    int key = entry.getKey();
    int value = entry.getValue();
}
```

---

### **Real-World Examples from Repository:**

#### **1. Library Management System**
```java
List<String> books = new ArrayList<>();      // All books
Set<String> authors = new HashSet<>();       // Unique authors
Queue<String> borrowQueue = new LinkedList<>(); // Student requests
Map<Integer, String> bookRecords = new HashMap<>(); // Book ID -> Name
```

#### **2. Exam Management System**
```java
List<String> subjects = new ArrayList<>();   // Exam subjects (ordered)
Set<String> students = new HashSet<>();      // Unique students
Queue<String> examQueue = new LinkedList<>();// Entry queue (FIFO)
Map<Integer, Integer> studentMarks = new HashMap<>(); // Roll No -> Marks
```

---

## 3️⃣ SOCKET PROGRAMMING

### **Definition**
Socket programming enables **network communication** between two computers using **Client-Server** architecture.

### **Key Concepts:**

| Term | Description |
|------|-------------|
| **Socket** | Endpoint for network communication |
| **ServerSocket** | Waits for incoming client connections |
| **Port** | Virtual door (0-65535), e.g., 5000 |
| **IP Address** | Computer's network address (127.0.0.1 = localhost) |
| **Stream** | Data flow between client and server |

---

### **A. SERVER-SIDE PROGRAMMING**

**Example from Repository:**
```java
import java.net.*;
import java.io.*;

public class Server {
    public static void main(String[] args) throws IOException {
        // Step 1: Create ServerSocket on port 5000
        ServerSocket ss = new ServerSocket(5000);
        System.out.println("Waiting for Client...!");
        
        // Step 2: Accept incoming connection
        Socket socket = ss.accept();
        System.out.println("Client found");
        
        // Step 3: Set up Input/Output streams
        DataInputStream input = new DataInputStream(socket.getInputStream());
        DataOutputStream output = new DataOutputStream(socket.getOutputStream());
        BufferedReader reader = new BufferedReader(new InputStreamReader(System.in));
        
        // Step 4: Communication loop
        String message = "";
        String reply = "";
        while (!message.equals("over")) {
            // Read message from client
            message = input.readUTF();
            System.out.println("Client: " + message);
            
            // Send reply
            System.out.println("Server: ");
            reply = reader.readLine();
            output.writeUTF(reply);
        }
        
        // Step 5: Close resources
        socket.close();
        ss.close();
    }
}
```

**Server Flow:**
1. Create ServerSocket (listening port)
2. Wait for client connection (accept())
3. Receive data from client
4. Send response to client
5. Close socket

---

### **B. CLIENT-SIDE PROGRAMMING**

**Example from Repository:**
```java
import java.net.*;
import java.io.*;

public class Client {
    public static void main(String[] args) throws IOException {
        // Step 1: Connect to server
        Socket socket = new Socket("127.0.0.1", 5000); // localhost, port 5000
        System.out.println("Connected to server");
        
        // Step 2: Set up Input/Output streams
        DataInputStream input = new DataInputStream(socket.getInputStream());
        DataOutputStream output = new DataOutputStream(socket.getOutputStream());
        BufferedReader reader = new BufferedReader(new InputStreamReader(System.in));
        
        // Step 3: Communication loop
        String message = "";
        String reply = "";
        while (!message.equals("over")) {
            // Send message to server
            System.out.print("Client: ");
            message = reader.readLine();
            output.writeUTF(message);
            
            // Receive reply from server
            reply = input.readUTF();
            System.out.println("Server: " + reply);
        }
        
        // Step 4: Close socket
        socket.close();
    }
}
```

**Client Flow:**
1. Create Socket connection to server
2. Get input/output streams
3. Send data to server
4. Receive response
5. Close socket

---

### **Communication Flow Diagram:**
```
CLIENT                          SERVER
  |                              |
  |------- Connect (port 5000) -->|
  |                         Accept |
  |                              |
  |------- Send Message -------->|
  |                         Receive |
  |<------ Send Reply -----------|
  |                         Reply |
  |                              |
  |------- "over" ---------->|  Close
  | Close                    |
```

---

### **Important Classes:**
- **Socket** - Client socket
- **ServerSocket** - Server socket
- **DataInputStream** - Read data
- **DataOutputStream** - Write data
- **BufferedReader** - Read user input
- **InputStreamReader** - Convert byte stream to character stream

---

## 4️⃣ FILE HANDLING

### **Definition**
File handling involves creating, reading, writing, and modifying files on disk.

### **File Handling Steps:**

**Example from Repository:**
```java
import java.io.File;
import java.io.FileWriter;
import java.io.IOException;
import java.util.Scanner;

public class FileHandlingClass {
    public static void main(String[] args) throws IOException {
        
        // Step 1: Create a File object
        File myFile = new File("javaClass.txt");
        myFile.createNewFile();  // Create physical file on disk
        
        // Step 2: Write to file
        FileWriter myWriter = new FileWriter("javaClass.txt");
        myWriter.write("Student ID:121212");
        myWriter.close();  // Important: Close writer
        
        // Step 3: Read from file
        Scanner myReader = new Scanner(myFile);
        String data = myReader.nextLine();
        System.out.println(data);  // Output: Student ID:121212
    }
}
```

---

### **Key Classes:**

| Class | Purpose |
|-------|---------|
| **File** | Represent file/directory path |
| **FileWriter** | Write text to file |
| **FileReader** | Read text from file |
| **Scanner** | Read data using tokens |
| **BufferedReader** | Read large files efficiently |
| **PrintWriter** | Write formatted text |

---

### **Common Operations:**

#### **1. Create File**
```java
File file = new File("filename.txt");
file.createNewFile();  // Creates file if doesn't exist
```

#### **2. Write to File**
```java
FileWriter writer = new FileWriter("file.txt");
writer.write("Content here");
writer.close();  // Always close!
```

#### **3. Read from File**
```java
Scanner scanner = new Scanner(file);
while (scanner.hasNextLine()) {
    String line = scanner.nextLine();
    System.out.println(line);
}
scanner.close();
```

#### **4. Check File Properties**
```java
File file = new File("data.txt");
file.exists();      // Check if exists
file.isFile();      // Check if it's a file
file.isDirectory(); // Check if it's a directory
file.length();      // Get file size
file.delete();      // Delete file
```

---

### **File I/O Exceptions:**
```java
try {
    // File operations
} catch (IOException e) {
    System.out.println("Error: " + e.getMessage());
}
```

**Common Exceptions:**
- `FileNotFoundException` - File doesn't exist
- `IOException` - I/O operation failed
- `SecurityException` - Access denied

---

## 5️⃣ VIVA PRACTICE QUESTIONS

### **OOP Four Pillars**

**1. Encapsulation**
- Q: What is encapsulation and why is it important?
- A: Bundling data and methods into a class, hiding implementation details to protect data integrity.

- Q: How do you achieve encapsulation?
- A: Using private variables, public getter/setter methods.

**2. Inheritance**
- Q: What is inheritance? Give an example.
- A: A class inherits properties from another class using `extends` keyword. Example: `public class Character extends Game`

- Q: Can a class inherit from multiple classes in Java?
- A: No, Java supports only single inheritance.

**3. Polymorphism**
- Q: Differentiate between overloading and overriding.
- A: 
  - **Overloading:** Same method name, different parameters (compile-time)
  - **Overriding:** Child class redefines parent class method (runtime)

- Q: What is the purpose of @Override annotation?
- A: Tells compiler that method is overriding parent's method; helps catch errors.

**4. Abstraction**
- Q: What is the difference between abstract class and interface?
- A: Abstract class can have concrete methods; interface is complete abstraction. Interface uses multiple inheritance; abstract class uses single inheritance.

- Q: Can you instantiate an interface?
- A: No, interfaces cannot be instantiated directly.

---

### **Collections**

**1. When to use List, Set, Map, Queue?**
- **List:** When order matters and duplicates allowed (ArrayList, LinkedList)
- **Set:** When unique elements needed (HashSet, TreeSet)
- **Queue:** FIFO operations (LinkedList, PriorityQueue)
- **Map:** Key-value pairs (HashMap, TreeMap)

**2. Difference between ArrayList and LinkedList?**
- **ArrayList:** Faster access, slower insertion/deletion
- **LinkedList:** Slower access, faster insertion/deletion

**3. Why HashSet doesn't allow duplicates?**
- Uses hash code and equals() method to determine uniqueness.

**4. How to iterate Map?**
```java
for (Map.Entry<K, V> entry : map.entrySet()) {
    K key = entry.getKey();
    V value = entry.getValue();
}
```

---

### **Socket Programming**

**1. Explain Client-Server architecture.**
- Server waits for connections; Client initiates connection.
- Communication via sockets using input/output streams.

**2. What port number did you use in your example?**
- Port 5000 (Can be any port 1024-65535)

**3. What is the difference between DataInputStream and Scanner?**
- **DataInputStream:** Reads primitive data types
- **Scanner:** Tokenizes and parses input

**4. Why is it important to close sockets?**
- Releases network resources and allows other connections.

---

### **File Handling**

**1. Steps to read a file?**
- Create File object → Create Scanner/Reader → Read data → Close stream

**2. What happens if file doesn't exist?**
- `FileNotFoundException` is thrown

**3. Why should you close file streams?**
- Releases file locks and system resources

**4. Difference between FileWriter and PrintWriter?**
- **FileWriter:** Basic character writing
- **PrintWriter:** Formatted output with print(), println() methods

---

## 6️⃣ QUICK REFERENCE SUMMARY

### **OOP Pillars Checklist:**
- [ ] **Encapsulation:** Private variables + Public getter/setter
- [ ] **Inheritance:** `extends` keyword, Parent-Child relationship
- [ ] **Polymorphism:** Method overloading + Method overriding
- [ ] **Abstraction:** Interface/Abstract class implementation

### **Collections Quick Tips:**
- [ ] List = Ordered, Duplicates OK
- [ ] Set = Unordered, No Duplicates
- [ ] Queue = FIFO, Insertion at rear
- [ ] Map = Key-Value pairs, Unique keys

### **Socket Programming Checklist:**
- [ ] Server: ServerSocket → accept() → communicate → close()
- [ ] Client: Socket → connect → communicate → close()
- [ ] Use DataInputStream/DataOutputStream for streams
- [ ] Port number: Any available port (e.g., 5000)

### **File Handling Checklist:**
- [ ] Create: File → createNewFile()
- [ ] Write: FileWriter → write() → close()
- [ ] Read: Scanner/BufferedReader → read data → close()
- [ ] Always handle IOException

---

## 📌 Important Keywords to Remember:

| Keyword | Purpose |
|---------|---------|
| `extends` | Inheritance |
| `implements` | Implement interface |
| `@Override` | Override parent method |
| `abstract` | Abstract class/method |
| `interface` | Complete abstraction |
| `new` | Create object instance |
| `this` | Current object reference |
| `throws` | Exception propagation |
| `try-catch` | Exception handling |
| `ArrayList`, `HashMap`, etc. | Collection classes |

---

## 🎯 Final Tips for VIVA:

1. **Be clear on OOP concepts** - Understand all 4 pillars deeply
2. **Use examples** - Reference code from the repository
3. **Know the differences** - ArrayList vs LinkedList, List vs Set, etc.
4. **Understand Socket Flow** - Draw client-server communication diagram
5. **File operations** - Know create, read, write, delete operations
6. **Code walkthrough** - Be ready to explain any code from repository
7. **Use Case scenarios** - Relate concepts to real-world applications

---

**Good Luck with your Lab Assessment & VIVA! 🚀**

**Date:** 13/06/2026  
**Topics:** OOP Four Pillars | Collections | Socket Programming | File Handling
