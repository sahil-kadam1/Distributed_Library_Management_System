# Distributed Library Management System (DLMS)

A distributed library management system built with Python that demonstrates key concepts of distributed systems including load balancing, mutual exclusion, Lamport timestamps, and fault tolerance.

## Table of Contents

- [Features](#features)
- [System Architecture](#system-architecture)
- [Components](#components)
- [Distributed Systems Concepts](#distributed-systems-concepts)
- [Installation & Setup](#installation--setup)
- [Running the System](#running-the-system)
- [Usage](#usage)
- [Data Models](#data-models)
- [Communication Protocol](#communication-protocol)
- [Project Structure](#project-structure)

## Features

- **Distributed Book Management**: Multiple servers managing book inventory
- **Load Balancing**: Round-robin distribution of requests across servers
- **Mutual Exclusion**: Critical section protocol for concurrent access control
- **Clock Synchronization**: Lamport timestamps for event ordering
- **Fault Tolerance**: Election mechanism for handling process failures
- **Data Replication**: Separate MongoDB instances on each server
- **User Interface**: Client-side operations for viewing and borrowing books

## System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                          User Clients                            │
│                    (user.py - Client Interface)                 │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                        Load Balancer                             │
│                   (Port 9000 - Round Robin)                     │
└─────────────────────────────────────────────────────────────────┘
                              │
              ┌───────────────┴───────────────┐
              ▼                               ▼
┌───────────────────────┐         ┌───────────────────────┐
│     Server 1          │         │     Server 2          │
│   (Port 8000)         │         │   (Port 8001)         │
│                       │         │                       │
│  MongoDB: dlms        │         │  MongoDB: dlms_copy   │
│  - bookData           │         │  - bookData           │
│  - borrowedBooks      │         │  - borrowedBooks      │
└───────────────────────┘         └───────────────────────┘
              │                               │
              └───────────────┬───────────────┘
                              ▼
                      XML-RPC Communication
                      (Cross-server coordination)
```

## Components

### 1. **manager.py**
Central management logic for coordinating operations across the distributed system.

**Functions:**
- `send_addBook_request()`: Adds a new book to the system
- `send_viewBooks_request()`: Views all available books
- `send_viewBorrowedBooks_request()`: Views borrowed books by a user
- `send_borrowBook_request()`: Borrows a book from the library
- `send_returnBook_request()`: Returns a borrowed book

**Features:**
- Uses Lamport timestamps for request ordering
- Communicates with servers via XML-RPC
- Maintains global request counter

### 2. **server1.py** (Port 8000)
First server instance managing part of the library inventory.

**Database:** `dlms` (MongoDB)
- `bookData`: Collection of available books
- `borrowedBooks`: Collection of borrowed book records

**Features:**
- Critical section protocol for mutual exclusion
- Request queue management
- Cross-server coordination with Server 2
- Lamport timestamp updates

### 3. **server2.py** (Port 8001)
Second server instance managing part of the library inventory.

**Database:** `dlms_copy` (MongoDB)
- `bookData`: Collection of available books
- `borrowedBooks`: Collection of borrowed book records

**Features:**
- Identical to Server 1 (symmetric design)
- Communicates with Server 1 via XML-RPC
- Implements critical section protocol
- Handles concurrent access requests

### 4. **user.py**
User/client interface for interacting with the distributed system.

**Functions:**
- `send_load_balancer_request()`: Routes requests through load balancer
- `send_viewBooks_request()`: Views catalog of available books
- `send_viewBorrowedBooks_request()`: Views user's borrowed books
- `send_borrowBook_request()`: Borrows a book
- `send_returnBook_request()`: Returns a book

**Features:**
- Uses user-level Lamport timestamps
- Interacts with load balancer for request distribution

### 5. **load_balancer.py**
Distributes incoming requests across available servers.

**Algorithm:** Round-Robin
- Listens on port 9000
- Maintains server pool [8000, 8001]
- Cyclically distributes requests

### 6. **election.py**
Fault tolerance mechanism for handling process failures.

**Features:**
- Ring-based election protocol
- Failure detection using active status
- Leader election based on maximum process ID
- Handles process recovery scenarios

## Distributed Systems Concepts

### 1. **Load Balancing**
- **Type**: Round-robin
- **Purpose**: Distribute client requests evenly across servers
- **Implementation**: Simple modulo-based distribution

### 2. **Mutual Exclusion (Critical Section)**
- **Purpose**: Ensure only one process accesses shared resources at a time
- **Implementation**: Request queue with single active process tracking
- **Protocol**: First-come-first-served with waiting mechanism

### 3. **Lamport Timestamps**
- **Purpose**: Partial ordering of events in distributed system
- **Implementation**: Global counter incremented for each request
- **Formula**: `max(recv_timestamp, local_counter) + 1`

### 4. **Data Replication**
- **Purpose**: Redundancy and availability
- **Implementation**: Separate MongoDB instances on each server
- **Synchronization**: Cross-server XML-RPC communication

### 5. **Fault Tolerance**
- **Purpose**: Handle process failures gracefully
- **Implementation**: Election algorithm for leader selection
- **Mechanism**: Ring-based consensus with active status tracking

## Installation & Setup

### Prerequisites
- Python 3.x
- MongoDB (running on localhost:27017)
- No external dependencies required (standard library only)

### Dependencies
The system uses only Python standard library modules:
- `xmlrpc.client` / `xmlrpc.server` - Remote procedure calls
- `pymongo` - MongoDB connectivity
- `os` - Process ID retrieval

### Setup Steps

1. **Install MongoDB** (if not already installed)
   ```bash
   sudo apt update
   sudo apt install mongodb
   sudo systemctl start mongod
   ```

2. **Install PyMongo** (MongoDB Python driver)
   ```bash
   pip install pymongo
   ```

3. **Create MongoDB databases**
   The system expects the following databases to exist:
   - `dlms` (used by Server 1)
   - `dlms_copy` (used by Server 2)

4. **Initialize collection data**
   Place sample data in `Collections/` directory:
   - `bookData.json` - Book inventory
   - `borrowedBooks.json` - Borrowed books records

## Running the System

### Step 1: Start MongoDB
```bash
mongod --dbpath /var/lib/mongodb
```

### Step 2: Start Load Balancer (Terminal 1)
```bash
python3 load_balancer.py
```

### Step 3: Start Server 1 (Terminal 2)
```bash
python3 server1.py
```

### Step 4: Start Server 2 (Terminal 3)
```bash
python3 server2.py
```

### Step 5: Run Manager Operations (Terminal 4)
```bash
python3 manager.py
```

### Step 6: Run User Operations (Terminal 5)
```bash
python3 user.py
```

## Usage

### Adding a Book (via manager.py)
```
Enter title of the book: The Great Gatsby
Enter name of author: Fitzgerald, F. Scott
Enter number of copies: 5
```

### Viewing Books (via manager.py or user.py)
```
Available books:
- Book Title 1
- Book Title 2
- Book Title 3
```

### Borrowing a Book (via user.py)
```
Enter your name: John
Enter book title: The Great Gatsby
```

### Returning a Book (via user.py)
```
Enter your name: John
Enter book title: The Great Gatsby
```

### Viewing Borrowed Books (via user.py)
```
Enter your name: John
```

## Data Models

### Book Document
```json
{
  "_id": "$oid_value",
  "title": "Book Title",
  "author": "Author Name",
  "quantity": 10
}
```

### Borrowed Book Document
```json
{
  "_id": "$oid_value",
  "title": "Book Title",
  "userName": "User Name",
  "timeStamp": 12345
}
```

## Communication Protocol

### XML-RPC Methods
- `addBook(title, author, quantity, pid, timestamp)` - Add a book
- `viewBooks(pid, timestamp)` - View all books
- `viewBorrowedBooks(userName, pid, timestamp)` - View borrowed books
- `borrowBook(title, userName, pid, timestamp)` - Borrow a book
- `returnBook(title, userName, pid, timestamp)` - Return a book
- `round_robin()` - Get next server from load balancer

### Message Format
All inter-process communication uses XML-RPC with:
- **Client Process ID (pid)**: Unique identifier for each process
- **Lamport Timestamp**: For request ordering and conflict resolution
- **Request-Response Pattern**: Synchronous communication

## Project Structure

```
Distributed_Library_Management_System/
│
├── manager.py              # Central management logic
├── server1.py              # Server instance 1 (Port 8000)
├── server2.py              # Server instance 2 (Port 8001)
├── user.py                 # User/client interface
├── load_balancer.py        # Round-robin load balancer
├── election.py             # Fault tolerance/election mechanism
├── README.md               # This file
│
└── Collections/
    ├── bookData.json       # Sample book data
    └── borrowedBooks.json  # Sample borrowed books
```

## Future Enhancements

- [ ] Implement Paxos or Raft consensus algorithm
- [ ] Add distributed locking mechanism
- [ ] Implement eventual consistency for data replication
- [ ] Add monitoring and health check endpoints
- [ ] Create REST API layer
- [ ] Add web frontend for user interface
- [ ] Implement book reservation system
- [ ] Add fine calculation for overdue books
- [ ] Create admin dashboard for system monitoring

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is open source and available under the MIT License.

## Acknowledgments

- Distributed Systems concepts based on Lamport's Logical Clocks
- XML-RPC for reliable inter-process communication
- MongoDB for NoSQL data storage
