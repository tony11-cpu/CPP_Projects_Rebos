# C++ Banking System 🏦

A production-grade console-based banking management system with dual-interface architecture — admin portal + functional ATM simulation.

> **Note:** This is my first real software project. Every line represents a learning milestone. 🚀

---

## Overview

Complete banking ecosystem with two modes:

- **Bank Management Portal** — Staff interface for client/user management, transactions, and permission controls
- **ATM Interface** — Client self-service: withdrawals, deposits, balance checking, transaction history

---

## Features

### Administrative
- ✅ Client CRUD (Create, Read, Update, Delete)
- 👥 User management with role-based permissions
- 💸 Deposit & withdrawal processing
- 📊 Individual & total balance reporting
- 🔐 Permission-gated menu access

### ATM Client
- 🔑 PIN-based authentication
- ⚡ Quick withdraw (20, 50, 100, 200, 400, 600, 800, 1000)
- 💰 Normal withdraw (any amount, multiples of 5)
- 📥 Deposits
- 👁️ Balance checking
- 📜 Transaction history with timestamps

### Technical
- 🔧 Bitwise permission system (powers of 2: 1,2,4,8,16,32,64,-1)
- 💾 Text-file persistence with `#//#` delimiter
- ⚠️ Input validation & error handling
- 📏 Formatted console tables via `<iomanip>`

---

## Tech Stack

| Component | Details |
|-----------|---------|
| 🖥️ Language | C++ (C++14) |
| 🛠️ Build Tool | Visual Studio |
| 📦 Dependencies | None — pure stdlib |
| 💽 Storage | Plain-text files |

---

## Architecture

### Data Model (3 Structs)
```
sClient → AccountNumber, PinCode, Name, Phone, Balance
sUser   → Name, Password, Permissions
sDate   → Year, Month, Day, WhatTrans
```

### Permission System
```cpp
if (CurrentUSer.Permissions & Permission) { /* grant access */ }
```
Each permission is a bit flag; combine via OR, check via AND.

### Persistence
- Custom `#//#` delimiter format
- Full file rewrite on modifications
- Separate files: Clients.txt, Users.txt, OldTransactions.txt

### Menu Design
- Enum-driven navigation
- Switch-based dispatch
- Clear screen vs. action separation

---

## How It Works

1. **Startup** — Choose ATM (1) or Bank Management (2)
2. **Auth** — Validate against Clients.txt or Users.txt
3. **RBAC** — Menu filters by user permissions
4. **Transactions** — Admin: select client → operation → confirm → save; ATM: authenticate → operation → validate → execute → log

---

## Setup

1. Open `CPP_BankProject.vcxproj` in Visual Studio
2. Press **F5** to build and run
3. Select mode: `1` = ATM, `2` = Management

Create users/clients through Management on first run.

---

## Data Files

| File | Purpose |
|------|---------|
| 📁 Clients.txt | Account number, PIN, name, phone, balance |
| 📁 Users.txt | Username, password, permission bitmask |
| 📁 OldTransactions.txt | Timestamped transaction log |

---

## Key Implementation

- `std::getline` + `std::ws` for robust input
- Custom `SplitString()` for delimiter parsing
- `ctime` for system date
- `<iomanip>` for column alignment

---

## Future Improvements

- 🗄️ SQLite migration
- 🔐 PIN/password encryption
- 🧪 Unit tests
- 🏗️ OOP refactoring (classes)
- ⌨️ Password input masking
- ↩️ Transaction rollback

---

## What I Learned

- 💻 File I/O (`fstream`)
- 🏗️ Struct-based data modeling
- 🔧 Bitwise operations
- 📚 Vector management
- ✂️ String parsing
- 🎨 Console UI design
- 🛡️ Input validation

This project is the foundation of my software journey — from low-level C++ concepts to a complete, functional system. 🌟
