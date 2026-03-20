# 💸 Splitwise Application

![Java](https://img.shields.io/badge/Java-11-blue)
![Build](https://img.shields.io/badge/Maven-Build-orange)
![Status](https://img.shields.io/badge/Status-Active-success)

---

## 📌 Overview

The **Splitwise Application** is a backend system designed to manage and split expenses among a group of users. It simplifies tracking who owes whom and minimizes the number of transactions required to settle debts.

This project demonstrates strong **Low-Level Design (LLD)** skills, **object-oriented design**, and **real-world financial workflow modeling**.

---

## 🚀 Features

* 👥 User management
* 💰 Add and split expenses (equal / exact / percentage)
* 📊 Track balances between users
* 🔄 Simplify debts (minimize transactions)
* 📄 Expense history tracking
* 💳 Settle up between users

---

## 🧠 Design Highlights

* Layered Architecture (**Controller → Service → Model**)
* Separation of Concerns
* Extensible design for multiple split types
* Efficient balance tracking using data structures

---

## 🛠️ Tech Stack

| Category   | Technology                         |
| ---------- | ---------------------------------- |
| Language   | Java 11                            |
| Build Tool | Maven                              |
| Concepts   | OOP, LLD, Collections, Graph Logic |

---

## 🔄 System Flow

```text id="l2y8vd"
Add Expense → Split Among Users
            ↓
     Update Balances
            ↓
   Track Who Owes Whom
            ↓
   Simplify Transactions
            ↓
       Settle Up
```

---

## 🧪 Sample Use Case

* User A pays ₹1000 for a group of 4
* Expense split equally → each owes ₹250
* System updates balances
* Users can settle up later with minimum transactions

---

## 📈 Future Enhancements

* 🌐 REST APIs using Spring Boot
* 🗄️ Database integration
* 📱 Mobile/Web UI
* 🔐 Authentication & authorization
* 📊 Analytics (spending patterns)

---

## 💡 Learning Outcomes

* Designing financial systems
* Implementing split algorithms
* Managing shared balances
* Applying OOP & LLD principles

---
