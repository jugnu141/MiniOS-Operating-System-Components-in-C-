
# MiniOS – Operating System Components in C++

![C++](https://img.shields.io/badge/C++-17-blue)
![Platform](https://img.shields.io/badge/Platform-Linux-orange)
![Build](https://img.shields.io/badge/Build-CMake-green)
![License](https://img.shields.io/badge/License-MIT-yellow)
![Status](https://img.shields.io/badge/Status-In%20Development-blue)

## Overview

MiniOS is a modular systems programming project focused on exploring and implementing fundamental operating system concepts using modern C++.

The project bridges theoretical knowledge of operating systems with practical implementations of memory management, CPU scheduling, execution contexts, threading, and resource management.

MiniOS runs in user space on an existing operating system. It is not a standalone bootable operating system.

---

## Objectives

- Explore the internal working of operating systems.
- Implement core OS algorithms using C++.
- Understand low-level memory management.
- Study process scheduling and context switching.
- Explore concurrency and synchronization.
- Develop practical systems programming and debugging skills.

---

## Technology Stack

| Technology | Purpose |
|------------|---------|
| C++17 | Core implementation |
| C | Low-level programming interfaces |
| Linux | Development environment |
| POSIX APIs | System-level operations |
| CMake | Build management |
| GCC / Clang | Compilation |
| GDB | Debugging |
| Git | Version control |

---

## Project Structure

```text
MiniOS/
├── 01-memory-manager/
├── 02-process-scheduler/
├── 03-thread-library/
├── .gitignore
├── testing.cpp
├── LICENSE
└── README.md
```

---

## Core Modules

### 1. Memory Manager

Explores dynamic memory allocation and heap management through custom memory management techniques.

Topics covered:

- Heap memory organization
- Dynamic memory allocation
- Pointer arithmetic
- Free-list allocation
- Memory fragmentation
- Memory alignment
- Memory pool management

OS concepts:

Heap, stack, memory allocation, internal fragmentation,
external fragmentation, and resource management.

### 2. Process Scheduler

Simulates CPU scheduling policies used by operating
systems to manage process execution.

Scheduling algorithms explored:

- First Come First Served (FCFS)
- Shortest Job First (SJF)
- Round Robin (RR)
- Priority Scheduling
- Priority Scheduling with Aging

Key performance metrics:

- Waiting time
- Turnaround time
- Response time
- CPU utilization
- Throughput

OS concepts:

Process Control Block (PCB), ready queues, scheduling
policies, starvation, fairness, and context switching.

### 3. User-Space Thread Library

Explores cooperative thread execution and execution
context management in user space.

Topics covered:

- Thread lifecycle management
- Thread creation and termination
- Cooperative scheduling
- Context saving and restoration
- Thread yielding
- Stack management
- Synchronization fundamentals

OS concepts:

Threads, execution context, concurrency, race conditions,
context switching, and synchronization.

---

## Development Roadmap

| Module | Status |
|--------|--------|
| Memory Manager | Available |
| CPU Scheduler | Available |
| User-Space Thread Library | Available |
| Virtual Memory Simulator | Planned |
| Inter-Process Communication | Planned |
| File System Simulator | Planned |
| Unix-like Shell | Planned |
| Bootloader | Future Scope |

Available modules are under development and testing.

### Virtual Memory Simulator

- Paging and address translation
- Page tables
- Translation Lookaside Buffer (TLB)
- FIFO, LRU, Optimal and Clock page replacement
- Page fault analysis

### Inter-Process Communication

- Pipes
- Shared memory
- Message queues
- Semaphores
- Producer-consumer synchronization

### File System Simulator

- Inode management
- Block allocation
- File and directory operations
- Persistent storage
- Basic crash recovery

### Unix-like Shell

- Command parsing
- Process creation using fork and exec
- Input/output redirection
- Pipes and signal handling
- Background process management

---

## Operating System Concepts

| Category | Concepts |
|----------|----------|
| Process Management | Scheduling, PCB, process lifecycle |
| Memory Management | Heap, allocation, fragmentation |
| Thread Management | Thread lifecycle, context switching |
| Concurrency | Race conditions, synchronization |
| Data Structures | Queues, linked lists, priority queues |
| Systems Programming | Pointers, resource management |
| Virtual Memory | Paging and page replacement (planned) |
| IPC | Shared memory and pipes (planned) |
| File Systems | Inodes and block allocation (planned) |

---

## Getting Started

### Prerequisites

- Linux or a compatible development environment
- GCC or Clang compiler with C++17 support
- CMake
- Make
- Git

### Clone the Repository

```bash
git clone https://github.com/jugnu141/MiniOS-Operating-System-Components-in-C-.git

cd MiniOS-Operating-System-Components-in-C-
```

### Build the Process Scheduler

If the module contains a CMake configuration:

```bash
cd 02-process-scheduler
cmake -S . -B build
cmake --build build
```

Run the generated executable from the build directory.

Other modules can be compiled independently according
to their available source files and build configurations.

---

## Learning Outcomes

This project provides practical exposure to:

- Low-level C++ programming
- Operating system architecture
- CPU scheduling algorithms
- Memory allocation strategies
- Thread lifecycle management
- Concurrency and synchronization
- Linux systems programming
- Algorithm design and complexity analysis
- Software debugging and resource management

---

## Applications

The concepts explored in MiniOS are relevant to:

- Operating system development
- Android platform engineering
- Linux systems programming
- Embedded software development
- Device platform engineering
- Concurrent software systems
- Performance-critical applications

---

## Future Enhancements

- Unified command-line interface
- Interactive scheduling visualization
- Memory allocation statistics
- Automated unit and integration tests
- Performance benchmarking
- Virtual memory simulation
- POSIX-based IPC implementation
- Improved documentation

---

## Maintainer

**Md Nawaz Alam**

B.Tech – Electronics and Communication Engineering  
Jaypee Institute of Information Technology, Noida

Interests: Software Engineering, Systems Programming,
Operating Systems, Backend Development and DSA.

- GitHub: [jugnu141](https://github.com/jugnu141)
- LinkedIn: [nawaz141](https://www.linkedin.com/in/nawaz141/)
- LeetCode: [jugnu141](https://leetcode.com/u/jugnu141/)

---

## Acknowledgements

This project builds upon the open-source
[OS-COMPONENTS-CPP](https://github.com/PoojaGoel-IIT/OS-COMPONENTS-CPP)
repository and is intended for continued learning,
experimentation and independent development.

Credit belongs to the original contributors for their
respective implementations.

---

## License

This project is distributed under the MIT License.
See the [LICENSE](LICENSE) file for details.
Original copyright and license notices are retained.

---

If you find this project useful, consider giving it a star!
