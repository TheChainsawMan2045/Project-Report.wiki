# Technical Documentation and Design

## Getting Started

### Requirements

Before running the system, make sure the following are installed:

- Python 3.x  
- PyShark  
- PostgreSQL  
- Flask  
- tshark (Wireshark CLI)

---

### Setup

1. Clone the repository:

2. Install dependencies:


3. Set up the PostgreSQL database:

- Create a database  
- Update connection credentials in the script  

---

### Running the System

1. Start the packet capture script:

2. Start the Flask application:


3. Open your browser and go to:
LocalHost

---

### Notes

- Root/sudo privileges may be required for packet capture  
- Ensure tshark is installed and accessible  
- Database must be running before starting the system  

## System Overview

This system is designed as a pipeline that captures, processes, stores, and visualizes network traffic data in real time.

### Pipeline

Interfaces → PyShark → Processing → Queue → Batch Insert → PostgreSQL → Flask GUI

---

## System Components

### Packet Capture (PyShark)
Captures live network traffic from one or more network interfaces.

### Packet Processing
Extracts key fields such as timestamp, source IP, destination IP, protocol, and additional packet details.

### Queue (Buffer Layer)
Acts as a buffer between packet capture and database operations, preventing packet loss during high traffic.

### Batch Processing
Groups packets together before inserting them into the database, improving performance.

### PostgreSQL Database
Stores structured packet data for persistence and querying.

### Flask GUI
Displays packet data in a user-friendly interface for real-time monitoring.

---

## Milestone Implementation & Reflection

###  Milestone 1 – Packet Capture

**Implementation:**
- Configured PyShark for live packet capture  
- Extracted key packet fields  

**Reflection:**
Initially, the focus was only on capturing packets. While this provided raw data, it quickly became clear that capture alone was not sufficient for meaningful analysis.

This led to the need for structured storage and further system development.

---

###  Milestone 2 – Data Storage Pipeline

**Implementation:**
- PostgreSQL schema  
- Implemented queue-based buffering  
- Added batch insertion using `execute_values`  

**Reflection:**
The original approach attempted to insert packets directly into the database. However, this created performance issues under higher traffic volumes.

To address this, a queue-based buffering system and batch insertion were introduced. This significantly improved efficiency and allowed the system to scale more effectively.

---

###  Milestone 3 – GUI Development

**Implementation:**
- Built Flask backend  
- Created routes to serve packet data  
- Developed a web-based table interface  

**Reflection:**
At this stage, the system was functional but not user-friendly. Viewing data through logs or database queries was inefficient.

The addition of a GUI transformed the system into a usable tool, making the data easier to interpret and analyze.

---

###  Milestone 4 – Enhancements

**Implementation:**
- Multi-interface packet capture  
- Interface mapping logic  
- SSL-secured database connection  
- Performance optimization improvements  

---

## Interface Mapping Logic

**Problem:**
PyShark does not always expose interface names directly.

**Solution:**
1. Attempt to retrieve the interface using `sniff_interface`  
2. Fallback to interface ID mapping  
3. Default to “unknown” if unresolved  

This ensures that each packet is associated with the correct network interface.

---

## Design Decisions

### Why PyShark?
- Simplifies packet capture  
- Provides structured access to packet data  

### Why PostgreSQL?
- Reliable relational database  
- Supports structured queries and indexing  

### Why Queue and Batching?
- Prevents packet loss  
- Improves database performance  
- Decouples capture from storage  

### Why Flask?
- Lightweight and easy to integrate  
- Enables rapid development of a GUI  

---