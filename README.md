# 🏦 ATM Simulator System

A Java Swing-based ATM Simulator System that simulates basic banking operations. This desktop application is developed using **Java**, **Swing**, **JDBC**, and **MySQL**, providing a simple graphical interface for users to perform common ATM transactions.

## 📌 Features

- 🔐 User Registration (Multi-step Signup)
- 💳 Secure Login using Card Number & PIN
- 💰 Deposit Money
- 💸 Cash Withdrawal
- ⚡ Fast Cash
- 📊 Balance Enquiry
- 🧾 Mini Statement
- 🔄 PIN Change
- 🗄️ MySQL Database Integration

## 🛠️ Tech Stack

- **Language:** Java
- **GUI:** Java Swing
- **Database:** MySQL
- **Database Connectivity:** JDBC
- **IDE:** VS Code / NetBeans
- **JDK:** Java 21 (Compatible with Java 8+)

## 📂 Project Structure

```
ATM-Simulator-System
│── src/
│   └── ASimulatorSystem/
│       ├── Login.java
│       ├── Signup.java
│       ├── Signup2.java
│       ├── Signup3.java
│       ├── Transactions.java
│       ├── Deposit.java
│       ├── Withdrawl.java
│       ├── FastCash.java
│       ├── BalanceEnquiry.java
│       ├── MiniStatement.java
│       ├── Pin.java
│       ├── Conn.java
│       └── icons/
│
├── lib/
│   ├── jcalendar-1.4.jar
│   └── mysql-connector-j.jar
└── README.md
```

## 🖥️ Screenshots

> Add screenshots of your application here.

Example:

- Login Page
- Signup Page
- Transactions Page
- Balance Enquiry
- Deposit & Withdrawal

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/ATM-Simulator-System.git
```

### 2. Open the project

Open the project in **VS Code** or **NetBeans**.

### 3. Install MySQL

Create a database:

```sql
CREATE DATABASE bankmanagementsystem;
```

Import the required SQL tables.

### 4. Add Required Libraries

Place these files inside the **lib** folder.

- jcalendar-1.4.jar
- mysql-connector-j.jar

Add both JAR files to the project's classpath.

### 5. Configure Database

Edit `Conn.java`

```java
Connection c = DriverManager.getConnection(
    "jdbc:mysql://localhost:3306/bankmanagementsystem",
    "root",
    "your_password"
);
```

Replace `your_password` with your MySQL password.

### 6. Run the Project

Run:

```
Login.java
```

## 📋 Requirements

- Java JDK 8 or above
- MySQL Server
- MySQL Workbench (Optional)
- VS Code or NetBeans
- JDBC Driver
- JCalendar Library

## 🚀 Future Improvements

- Password Encryption
- Transaction History Export
- Email Notifications
- Mobile Banking Version
- Admin Dashboard
- Online Banking Support

## 🤝 Contributing

Contributions are welcome.

1. Fork the repository
2. Create a new branch
3. Commit your changes
4. Push to your branch
5. Create a Pull Request

## 👨‍💻 Authors

Developed by:

- **Your Name**
- **Your Sister's Name**

## 📄 License

This project is created for educational and learning purposes.
