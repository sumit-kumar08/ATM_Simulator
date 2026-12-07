# 🏧 IIT Patna ATM Simulator

\<p align="center">   \<b>A GUI-Based ATM Simulation System Using Python and Tkinter\</b> \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/Python-3.x-blue?logo=python](https://img.shields.io/badge/Python-3.x-blue?logo=python)" alt="Python">   \<img src="[https://img.shields.io/badge/GUI-Tkinter-orange](https://img.shields.io/badge/GUI-Tkinter-orange)" alt="Tkinter">   \<img src="[https://img.shields.io/badge/Project-Completed-success](https://img.shields.io/badge/Project-Completed-success)" alt="Completed">   \<img src="[https://img.shields.io/badge/Storage-In--Memory-lightgrey](https://img.shields.io/badge/Storage-In--Memory-lightgrey)" alt="In-Memory"> \</p>

---

## 📌 Project Overview

The **IIT Patna ATM Simulator** is a desktop-based application developed using Python and Tkinter. It simulates basic ATM banking operations through a simple, interactive and user-friendly graphical interface.

The application allows users to securely log in using a PIN and perform various banking operations, including checking account balances, depositing money, withdrawing cash, viewing mini statements and changing their ATM PIN.

It also supports multiple predefined accounts, bilingual functionality (English and Hindi), and both on-screen and physical keyboard input.

## ✨ Features

- 🔐 **PIN Authentication:** Secure login using a 4-digit PIN.
- 🚫 **Account Lockout:** Account access is locked after three incorrect PIN attempts.
- 💰 **Balance Inquiry:** Check the available account balance.
- 💵 **Cash Deposit:** Deposit money with transaction limits.
- 🏧 **Cash Withdrawal:** Withdraw money with balance validation and withdrawal limits.
- 📄 **Mini Statement:** View the last five transactions with date, time and balance details.
- 🔑 **Change PIN:** Change the ATM PIN after verification.
- 🌐 **Bilingual Interface:** Switch between English and Hindi.
- ⌨️ **Interactive Keypad:** Supports both on-screen keypad and physical keyboard input.
- 👤 **Multiple Accounts:** Supports multiple predefined user accounts.
- 🎨 **User-Friendly GUI:** Attractive graphical interface developed using Tkinter.

## 🛠️ Technologies Used

| Technology / Module | Purpose                   |
| ------------------- | ------------------------- |
| Python 3            | Main programming language |
| Tkinter             | Graphical User Interface  |
| Tkinter Font        | Font customization        |
| Datetime            | Transaction date and time |

### Python Concepts Used

- Variables and data types
- Conditional statements
- Functions
- Loops
- Dictionaries and lists
- Event handling
- Exception handling
- GUI programming

## 💳 Demo Accounts

The application contains five predefined demo accounts.

| Account Holder | Demo PIN |
| -------------- | -------: |
| Vijay Kumar    |   `1234` |
| Sachin Kumar   |   `1111` |
| Sumit Kumar    |   `2222` |
| Saurav Kumar   |   `3333` |
| Sachin Kumar   |   `4444` |

**Note:** These are demonstration credentials for the project, not real banking credentials.

## ⚙️ Transaction Limits

| Transaction        | Limit             |
| ------------------ | ----------------- |
| Maximum Deposit    | ₹50,000           |
| Maximum Withdrawal | ₹20,000           |
| Withdrawal Amount  | Multiples of ₹100 |

The application validates transaction amounts before processing deposits and withdrawals.

## 📂 Project Structure

```text
ATM_Simulator/
│
├── ATM_Simulator.py
│
└── README.md
```

## 🚀 Installation and Setup

Follow these steps to run the project on your computer.

### 1. Install Python

Download and install Python 3 from:

[https://www.python.org/downloads/](https://www.python.org/downloads/)

### 2. Clone the Repository

Open your terminal or command prompt and execute:

```bash
git clone https://github.com/sumit-kumar08/ATM_Simulator.git
```

### 3. Open the Project Folder

```bash
cd ATM_Simulator
```

### 4. Run the Application

```bash
python ATM_Simulator.py
```

**Note:** Tkinter is generally included with standard Python installations. No additional third-party packages are required for this project.

## 🖥️ Application Operations

The ATM Simulator provides the following operations:

1. **Login:** Enter your account PIN to access the ATM.
2. **Balance Inquiry:** View your current account balance.
3. **Cash Deposit:** Enter an amount to deposit into your account.
4. **Cash Withdrawal:** Withdraw money within the permitted limits.
5. **Mini Statement:** View your recent transaction history.
6. **Change PIN:** Update your existing ATM PIN.
7. **Language Selection:** Switch between English and Hindi.
8. **Logout:** Exit the current account session.

## 🎯 Project Objectives

The main objectives of this project are:

- To develop a desktop-based ATM simulation application.
- To understand Python GUI development using Tkinter.
- To implement basic banking transaction logic.
- To understand functions, conditional statements and data structures.
- To implement PIN-based authentication and input validation.
- To improve practical programming and problem-solving skills.

## 💾 Data Storage

This project uses **in-memory storage** to maintain account information and transaction details during application execution.

- Account information is stored using Python data structures.
- Transaction history is maintained during the running session.
- No external database is used.
- Data is not permanently saved and resets when the application is restarted.

## 🔮 Future Enhancements

The project can be improved further by implementing:

- SQLite database integration for permanent data storage.
- Transaction history export in PDF format.
- ATM receipt generation.
- Admin dashboard for account management.
- Enhanced authentication and security features.
- Additional language support.

## ⚠️ Limitations

- This is an educational ATM simulation project.
- It does not connect to real banking networks.
- Demo accounts are predefined.
- Account information is stored temporarily in memory.
- It is not intended for real financial transactions.

## 👨‍💻 Project Information

| Details              | Information                |
| -------------------- | -------------------------- |
| Project Name         | IIT Patna ATM Simulator    |
| Project Type         | Python Programming Project |
| Programming Language | Python 3                   |
| GUI Framework        | Tkinter                    |
| Storage              | In-Memory                  |
| Project Status       | Completed                  |

## 📚 Learning Outcomes

Through this project, we gained practical experience in:

- Python programming and application development.
- Designing graphical user interfaces.
- Handling user inputs and button events.
- Implementing banking transaction logic.
- Using Python data structures.
- Testing and debugging applications.

## 📄 License

This project is developed for educational and academic purposes.

---

\<p align="center">
&#x20; \*\*🏧 IIT Patna ATM Simulator\*\*
&#x20; \<br>
&#x20; \<i>Developed using Python and Tkinter\</i>
&#x20; \<br>\<br>
&#x20; ⭐ Thank you for visiting this repository!
\</p>
