# Online Multi-Language Compiler

A lightweight, privacy-focused web-based compiler that supports **C, C++, Java, Python, and JavaScript**. The compiler executes code locally without relying on cloud storage or user accounts, ensuring a fast and secure experience.

## ✨ Features

* 🌍 Support for multiple programming languages

  * C
  * C++
  * Java
  * Python
  * JavaScript (Node.js)
* 📝 Monaco Editor (VS Code-like editor)
* 🎨 Dark/Light theme
* ⌨️ Custom input support
* ⚡ Custom execution time limit
* 💾 Custom memory limit
* ✨ Built-in code formatting
* 📋 Real-time compilation output
* 🛡️ Secure isolated code execution
* 🗑️ Automatic cleanup of temporary files
* 🔒 No login required
* ☁️ No cloud storage
* 📂 No user data or code is permanently stored

## 🏗️ How It Works

1. Write your code in the editor.
2. Select a programming language.
3. Provide custom input (optional).
4. Click **Run**.
5. The backend creates a temporary workspace.
6. Your code is compiled and executed.
7. The output is returned to the browser.
8. All temporary files are automatically deleted.

## 🛠️ Tech Stack

**Frontend**

* React
* Tailwind CSS
* Monaco Editor

**Backend**

* Node.js
* Express.js

**Execution**

* GCC / G++
* Java JDK
* Python
* Node.js
* Docker (recommended for sandboxing)

## 📌 Supported Languages

| Language   | Supported |
| ---------- | :-------: |
| C          |     ✅     |
| C++        |     ✅     |
| Java       |     ✅     |
| Python     |     ✅     |
| JavaScript |     ✅     |

## 🔒 Privacy

This project is designed to be **stateless**. It does not store user accounts, source code, or execution history. Every execution is isolated in a temporary workspace, which is deleted immediately after the program finishes.

## 📄 License

This project is licensed under the MIT License.

## 📥 Download

Clone the repository:

```bash
git clone https://github.com/utsav-02-20/Code-Compiler.git
cd Code-Compiler
```

Or download it directly from GitHub:

👉 **https://github.com/utsav-02-20/Code-Compiler**

---

⭐ If you find this project useful, consider giving it a star!

