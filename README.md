# Deadlock Detection and Recovery System

## Overview
This project implements deadlock detection and recovery mechanisms based on core
Operating System concepts. It simulates process–resource allocation scenarios and
identifies deadlock conditions using standard algorithms.

---

## Objectives
- Understand deadlock in operating systems
- Implement deadlock detection algorithms
- Simulate resource allocation and recovery
- Visualize deadlock scenarios for better clarity

---

## Key Concepts
- Deadlock
- Resource Allocation Graph
- Wait-for Graph
- Banker’s Algorithm
- Deadlock Recovery

---

## Project Structure
Deadlock-Detection/
│
├── main.py
├── simulator.py
├── visualization.py
│
├── algorithms/
│   ├── banker.py
│   ├── detection.py
│   └── recovery.py
│
└── README.md

---

## Algorithms Implemented
### Deadlock Detection
Detects cycles in the wait-for graph to identify deadlock conditions.

### Banker’s Algorithm
Ensures system safety by avoiding unsafe resource allocation states.

### Deadlock Recovery
Resolves deadlock by releasing resources from selected processes.

---

## Technologies Used
- Python 3
- Operating System Concepts
- Graph Algorithms

---

## How to Run
Run the main program using:
python main.py

---

## Learning Outcomes
- Practical understanding of deadlock handling
- Experience with OS-level algorithms
- Improved modular programming skills

---

## License
MIT License