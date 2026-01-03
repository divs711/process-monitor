# Process-Monitor

A Process Monitor for the Linux Operating System written in C++.

## Overview

Process-Monitor is a terminal-based application that displays real-time information about system resources and running processes on Linux. It uses the `/proc` virtual filesystem to gather system and process data, and presents it in a user-friendly, color-coded ncurses interface.

## High-Level System Design

The following ASCII flowchart illustrates the main components and data flow of the Process-Monitor:

```
┌──────────────┐
│   Main.cpp   │
└─────┬────────┘
	│
	▼
┌──────────────┐
│ DataControl  │
│  (DataInit)  │
└─────┬────────┘
	│
	▼
┌──────────────┐
│  SysInfo     │◄─────────────┐
└─────┬────────┘              │
	│                       │
	▼                       │
┌──────────────┐              │
│  ProcData    │              │
└─────┬────────┘              │
	│                       │
	▼                       │
┌──────────────┐              │
│ ProcParser   │──────────────┘
└─────┬────────┘
	│
	▼
┌──────────────┐
│ HelperFunc   │
└──────────────┘
```

**Description:**
- `Main.cpp` initializes the UI and orchestrates the display loop.
- `DataControl` (via `DataInit`) manages both system and process data, using `SysInfo` for system stats and `ProcData` for process details.
- `ProcParser` handles parsing and extracting information from `/proc` and other system files.
- `HelperFunc` provides utility functions for formatting and data conversion.

## Features
- Real-time system resource monitoring (CPU, RAM, uptime, etc.)
- Live process list with user, RAM usage, and command
- Color-coded ncurses interface

## Build Instructions

```
git clone https://github.com/div-sahu55/Process-Monitor.git
cd Process-Monitor
cmake -B build/
cd build
make
```

## Run Instructions

```
./process-monitor
```

## Usage
- Launch the application in a terminal that supports colors.
- The top window displays system information (OS, kernel, CPU, memory, uptime).
- The bottom window lists currently running processes with details.

## Requirements
- Linux OS with `/proc` filesystem
- C++17 or later
- ncurses library

## License
MIT

