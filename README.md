# 💥 QueueLine Data Structure Project - C++ Simulation

> Practical implementation of a **Queue Line system** built on top of the Queue data structure using C++ STL.  
> Simulates real-world queue management scenarios like banks, telecom offices, and government service centers.

---

## 🚀 Project Overview

This project is a **real-world simulation of a Queue Management scenario**.

Imagine visiting a government office, bank, or telecom company:

- You select a service from a touchscreen.
- A ticket is printed containing:
  - Ticket number
  - Printing time
  - Number of waiting clients
  - Expected service time
- You wait until your number appears on the display.

Each service has its own queue.

> **Important:** This project focuses on building the **engine behind the system**, not the full graphical interface.

---

## 🏢 Real-World Simulation

> This project simulates the **queue system used in telecom centers, government offices, banks, and service counters**.  

- Each service has its own queue.
- Tickets are issued with numbers and timestamps.
- The system calculates **waiting time** and **queue length** dynamically.
- Demonstrates how real-life queue management software works under the hood.

> This helps anyone reading understand **why this data structure matters in practice**.

---

## 🏗 Architecture & Design

The project introduces the main class:

### `clsQueueLine`
Represents a **complete service queue**:

- Manages ticket issuance.
- Stores all ticket information (number, issue time, waiting clients, expected service time) directly within the queue.
- Serves clients in order.
- Prints queue information.
- Calculates expected waiting times.

All tickets are stored inside a **standard STL queue**, ensuring FIFO behavior while maintaining safe printing.

> **Design Principles:** Clean separation, clear responsibility, and scalable structure.
---

## 🧩 Class Structure Overview

- **`clsQueueLine`** → Manages the queue, issues tickets, serves clients, and stores all ticket information (number, issue time, waiting clients, expected service time) directly within the queue.  
- Relationship: The queue inside `clsQueueLine` contains all ticket data in FIFO order.  

> This structure emphasizes **simplicity, clarity, and proper data encapsulation** without introducing unnecessary classes.
  
---

## ⚙ Core Functionalities

`clsQueueLine` supports:

- Issue new tickets
- Serve next client
- Check the next client in queue
- Print queue information
- Print tickets left-to-right
- Print tickets right-to-left
- Print full ticket details
- Calculate waiting times dynamically

---

## 🔄 Printing Strategy

- **Forward printing:** Copy the queue to a temporary queue to prevent data loss.
- **Reverse printing:** Copy the queue into a stack for natural LIFO order.

This demonstrates **practical interaction between**:

- Queue → FIFO (First-In-First-Out)  
- Stack → LIFO (Last-In-First-Out)

---

## 🧠 Why STL Queue & Stack?

We used:

- `std::queue`
- `std::stack`

Instead of custom implementations because:

- Handling advanced data types like classes and structs requires:
  - Copy constructors
  - Casting concepts
  - Advanced memory management

**Goal:** Focus on **learning concepts, connecting ideas, and applying them practically**.

---

## 🛡 Validation & Safety

- Validates dates and queue operations.
- Handles leap years and month-end scenarios.
- Prevents invalid queue manipulations.
- Supports safe printing using copies.
- Provides robust date calculation features:
  - Add/Subtract days, weeks, months, years, decades, centuries, millennia
  - Calculate business days and vacation days
  - Determine day-of-week, end-of-week, end-of-month, end-of-year

---

## 🎯 Learning Outcomes

This project teaches:

- Real-world queue applications
- Nested class design
- Efficient service line management
- Combining Queue & Stack
- Safe traversal of data structures
- Professional and clean code organization
- System-oriented thinking
- Applying OOP concepts in practical scenarios

> It emphasizes **structuring logic clearly and professionally**.

---

## 💡 Practical Use Cases

- Telecom company counters  
- Bank customer service queues  
- Government offices for appointments  
- Cafes or restaurants with numbered queues  

> Adding this section makes the project **more relatable to real-life applications**, and improves clarity and impact for a competition audience.

---

## 📦 Dependencies

- Standard C++ libraries:
  - `<iostream>`
  - `<string>`
  - `<vector>`
  - `<ctime>`
  - `<queue>`
  - `<stack>`

> No external libraries are required.

---

## 🌟 Future Enhancements

- GUI visualization of queues
- Support for multiple service counters
- Priority queue implementation
- Export ticket history to CSV or database
- Real-time notifications for customers

---

## 🤝 Contribution Guidelines

1. Fork the repository  
2. Create a branch: `git checkout -b feature-name`  
3. Make your changes  
4. Commit: `git commit -m "Add some feature"`  
5. Push: `git push origin feature-name`  
6. Open a Pull Request

---

## 📜 License

- Open-source for **educational purposes**.  
- Modify and distribute with proper credit to the author.

---


## 🔥 Final Thoughts

This project is more than just C++ code. It builds:

- Engineering thinking  
- Problem-solving skills  
- System-oriented design principles  


---

## 🚀 Milestone & Journey

- Last project in **C++**
- Final project in **Course 13 - Algorithms & Problem Solving - Level 5**
- First stage of learning roadmap complete

> Full of errors, debugging, confusion, challenges, persistence, and growth.  
> But we built strong foundations, learned, improved, and became stronger programmers.
