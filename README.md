# Hotel Management System (C++ Project)

## 📌 Overview

This Hotel Management System is a console‑based C++ application designed
to manage hotel operations such as room booking, customer records, menu
handling, billing, and administrative controls.\
It demonstrates Object-Oriented Programming (OOP) concepts including
**classes**, **encapsulation**, **static members**, **file handling**,
and **modular design**.

------------------------------------------------------------------------

## 🚀 Features

### 🔐 Admin Authentication

-   Secure login system\
-   3 attempt limit\
-   Username: `admin`\
-   Password: `******`

------------------------------------------------------------------------

## 🏨 Room Management

-   Book a room\
-   Modify customer details\
-   Delete customer record\
-   Search customer by name\
-   View allocated rooms\
-   Show number of vacant rooms\
-   Show total rooms\
-   Track available beds (Single/Double)\
-   Automatic fare calculation

**Room numbers:** 101--110\
**Bed rates:**\
- Single Bed → 800 NRS\
- Double Bed → 1200 NRS

------------------------------------------------------------------------

## 🍽️ Menu Management

System includes default menu items: - Breakfast -- 150 NRS\
- Lunch -- 250 NRS\
- Dinner -- 300 NRS\
- Snacks -- 100 NRS

Admin can: - Display menu\
- Update menu item price

------------------------------------------------------------------------

## 💾 Persistent Storage (File Handling)

All hotel records are saved to `records.txt` using file I/O so that: -
Customer data loads when program starts\
- Data is preserved after restart

------------------------------------------------------------------------

## 🧱 Code Structure

### Key Classes:

#### 1️⃣ `MenuItem`

Stores menu item name and price.

#### 2️⃣ `Menu`

Handles: - Displaying menu\
- Updating item prices

#### 3️⃣ `Hotel`

Responsible for: - Room booking\
- Editing records\
- Searching\
- Deleting\
- File saving/loading\
- Authentication\
- Menu handling

------------------------------------------------------------------------

## 📂 How to Compile & Run

### 🖥️ Windows (Command Prompt / PowerShell)

``` bash
g++ main.cpp -o hotel
./hotel
```

### 🐧 Linux / macOS

``` bash
g++ main.cpp -o hotel
./hotel
```

Make sure your file name matches (`main.cpp`, or adjust accordingly).

------------------------------------------------------------------------

## 📄 File Structure

    /HotelManagement
    │── main.cpp
    │── records.txt    (auto‑generated)
    │── README.md

------------------------------------------------------------------------

## 🧪 Input Validations

-   Room numbers must be between 101--110\
-   Bed type must be Single/Double\
-   Prevents booking an already‑occupied room\
-   Handles invalid input gracefully

------------------------------------------------------------------------

## 📝 Future Improvements

-   Add online payment simulation\
-   Include graphical UI\
-   Multi-user login support\
-   Add automatic receipt generation\
-   Add database integration (SQLite/MySQL)

------------------------------------------------------------------------

## 👨‍💻 Author

A fully functional hotel management system written in C++ with modular
and clean structure.\
Perfect for academic projects or practice in file handling & OOP in C++.

------------------------------------------------------------------------

## 📥 How to Use

1.  Run the program\
2.  Login as admin\
3.  From the main menu, choose any operation\
4.  Data is saved automatically\
5.  Exit safely using option **13**

------------------------------------------------------------------------

## ✔️ Version

**v1.0 --- Stable Console Edition**

------------------------------------------------------------------------

Enjoy using the Hotel Management System! 🎉
