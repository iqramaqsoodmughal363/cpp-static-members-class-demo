# 🚗 Static Members Demonstration in C++

> A clean C++ program illustrating the use of `static` data members within a class. It demonstrates how static members are shared across all objects of a class, maintaining a common property (e.g., color) for all car instances.

---

## 📋 Overview

This program showcases the concept of **Static Data Members** in C++. A static member belongs to the class itself rather than to any specific object. All instances of the class share the same static variable.

**Class Structure:**
- **`Car` Class**:
  - **Static Member:** `colour` (shared across all Car objects).
  - **Instance Members:** `brand`, `state`, `model`.
  - **Methods:** Constructor, `engineOn()`, `knowState()`, `isReady()`.

---

## 🧮 Program Logic & Execution Flow

1. A static string `colour` is declared in the `Car` class and defined globally as `"Red"`.
2. Two `Car` objects are created:
   - `chevy(1965, "Chevy Mint", "on")` – Initialized with state `"on"`.
   - `ferrari(1965, "Ferrari")` – Initialized with default state `"off"`.
3. `knowState()` prints a question about the car's readiness.
4. `isReady()` checks the `state`:
   - If `"on"`, it prints the shared `colour` and `brand` with a "ready to go!" message.
   - If `"off"`, it prints "not ready!".
5. Since `colour` is static, both cars share the same "Red" color.

---

## 💻 Sample Output
Is Chevy Mint ready?
Red Chevy Mint is ready to go!
Is Ferrari ready?
Red Ferrari is not ready!


---

## 🛠️ How to Compile and Run (Windows & Linux)

Follow the instructions below based on your operating system.

### 🪟 For Windows Users (Using MinGW/G++ or any C++ compiler)
| Step | Command |
| :---: | :--- |
| **1. Compile** | `g++ static_member_demo.cpp -o static_member_demo.exe` |
| **2. Run** | `static_member_demo.exe` |

> **Note:** If `g++` is not recognized, make sure MinGW is installed and added to your System PATH.

---

### 🐧 For Linux / macOS Users (Terminal)
| Step | Command |
| :---: | :--- |
| **1. Compile** | `g++ static_member_demo.cpp -o static_member_demo` |
| **2. Run** | `./static_member_demo` |

> **Prerequisite:** Ensure GCC/G++ is installed on your system. (On Linux: `sudo apt install g++` | On macOS: `xcode-select --install`)

---

## 📂 Project Structure
cpp-static-members-class-demo/
│
├── static_member_demo.cpp # Main source code file
└── README.md # Project documentation (this file)


---

## 👩‍💻 Author

**Iqra Maqsood Mughal**  
*C++ Developer | Programming Enthusiast*

---

## 📅 Date

**August 2, 2026**

---

## 📄 License

This project is open-source and intended for educational purposes.
