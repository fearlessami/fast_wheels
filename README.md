# Fast Wheels — Car Inventory System

A console-based car inventory and vehicle trading system built in **C++**, designed around three user roles: **buyer**, **seller**, and **admin**.

## Features

- Buyer registration and login
- Seller registration and login
- Admin login and management flow
- Vehicle listings for cars and bikes, including auction listings
- File-based data storage using text files for inventory and user records

## Tech stack

- **Language:** C++
- **Paradigm:** Object-oriented programming (classes for buyer, seller, admin, and vehicle)
- **Storage:** Plain-text files read and written with C++ file streams

## Project structure

- `main.cpp` — entry point and main menu (buyer / seller / admin)
- `buyer.h` — buyer registration, login, and buying flow
- `seller.h` — seller registration, login, and listing flow
- `admin.h` — admin login and management
- `vehicle.h` — vehicle model
- `*.txt` — sample inventory / auction data files used by the program

## How to run

Compile the program with a C++ compiler, for example:

```bash
g++ -std=c++17 -o fast_wheels main.cpp
./fast_wheels
```

Run it from the repository root so the program can find its data files.

## What this project demonstrates

- Modelling a multi-role system with object-oriented design
- Working with persistent data through file handling
- Building a complete menu-driven console application
