# 🏦 Bank Management System

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![OOP](https://img.shields.io/badge/OOP-Classes%20%26%20Objects-4B8BBE?style=for-the-badge)
![Interface](https://img.shields.io/badge/Interface-Console-555555?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Learning%20Project-orange?style=for-the-badge)

A console banking app I built to practise object-oriented design in Python.

## 📝 What it does
- Create an account with a number, owner name, starting balance and password
- Deposit, withdraw, and transfer between accounts
- Password check before a withdrawal or a transfer
- Show an account's balance

## ⚙️ How it works
- `BankAccount` represents one account and handles deposit, withdraw, transfer and balance
- `Bank` stores every account in a dictionary keyed by account number, and creates or looks them up
- A menu loop in the script runs everything from the terminal

## 🛠 Languages & Tools
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg" alt="python" width="45" height="45"/>

## 💻 How to Run
```bash
python main.py
```

## ⚠️ Note
Passwords are stored as plain text and accounts live in memory only, so this is a learning project, not a real banking system.
