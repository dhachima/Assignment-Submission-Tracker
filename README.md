# Assignment-Submission-Trackerss
# 🧾 Assignment Submission Tracker  
### Mini Project – Object Oriented Programming (OOPs)  
**Developed by:** D. Sudharshini  
**Institution:** Rajalakshmi Institute of Technology, Chennai  
**University:** Anna University  

---

## 📘 Project Overview  
The **Assignment Submission Tracker** is a Java-based application designed to simplify the process of tracking and managing student assignment submissions.  
It allows faculty to **add, view, and update** assignment details through a **user-friendly Swing GUI**, while the backend stores data securely in a **MySQL database** using **JDBC connectivity**.

This project showcases the practical application of **Object-Oriented Programming (OOP)** concepts such as classes, inheritance, encapsulation, and abstraction in real-world academic management.

---

## 🧠 Key Features  
✅ GUI-based frontend using **Java Swing**  
✅ Backend connectivity using **MySQL (via JDBC)**  
✅ Add, view, and update assignment details  
✅ MVC-based modular design  
✅ Persistent data storage and retrieval  
✅ Simple and lightweight interface suitable for academic use  

---

## 🏗️ System Architecture  

![System Architecture](System_Architecture_Diagram.png)

**Explanation:**  
1. **User / Faculty:** Interacts with the GUI interface.  
2. **Java Swing GUI:** Provides frontend for input and display.  
3. **Controller Layer:** Handles events and manages communication with the database.  
4. **JDBC Connector:** Acts as a bridge between Java and MySQL.  
5. **MySQL Database:** Stores and retrieves assignment details.  

---

## ⚙️ System Requirements  

| Component | Details |
|------------|----------|
| **Programming Language** | Java (JDK 17 or above) |
| **Database** | MySQL 8.0+ |
| **IDE** | IntelliJ IDEA / Eclipse / NetBeans |
| **Connector** | mysql-connector-j-8.0.xx.jar |
| **Operating System** | Windows / macOS / Linux |

---

## 🧩 Project Setup Instructions  

### 🔹 Step 1: Database Configuration  
Open MySQL and run the following commands:
```sql
CREATE DATABASE assignment_db;
USE assignment_db;

CREATE TABLE submis
