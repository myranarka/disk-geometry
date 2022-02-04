# disk-geometry

A comprehensive suite designed for deep filesystem probing, advanced partition management, and low-level device interaction within block storage systems. This repository provides tools for inspecting, analyzing, and manipulating the structure of disk partitions and underlying device characteristics.

## Overview

`disk-geometry` is a collection of low-level utilities implemented in C, focused on providing granular control and insight into block storage layouts. It serves as a powerful toolkit for developers and system administrators needing to understand the geometry, topology, and contents of raw block devices.

The suite encompasses modules for filesystem probing (such as F2FS and exFAT), partition manipulation, superblock parsing, device topology analysis (LVM integration), and specific hardware interactions.

## Features

*   **Deep Filesystem Probing:** Tools to probe and analyze various filesystem types, including F2FS and exFAT, providing detailed metadata.
*   **Partition Management:** Functions for iterating through partitions, analyzing disk structure using tools like `fdisk` logic, and resizing partition boundaries.
*   **Superblock Parsing:** Capabilities to parse critical filesystem superblock data for immediate structural information.
*   **Device Interaction:** Modules designed for low-level interaction with block devices and potential integration with graphical interfaces (e.g., Wayland).
*   **Block Storage Analysis:** Tools for analyzing system topology, such as LVM layout assessment.
*   **System Utilities:** Implementation of utilities for power tweaking, event handling, and specialized memory/device probing routines.

## Setup

This project requires a C compiler environment to build and run the associated binaries and modules.

### Prerequisites

*   A C compiler (e.g., GCC)
*   Build tools (e.g., Make)

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/myranarka/disk-geometry.git
    cd disk-geometry
    ```
2.  Compile the source files using the standard build process (details may be provided in accompanying build instructions):
    ```bash
    # Example compilation command
    make
    ```

## Repository Structure

The repository contains core source files, test engines, and configuration components:

*   `src/`: Contains the primary C source code implementing all filesystem probing, partition management, device interaction, and utility logic.
*   `dockerfile`: Provides instructions for containerizing the application environment.
*   `openai_schema.ts`, `remotion_guide.ts`, `use_delete_bookmark.ts`: Supplementary files potentially containing guides or schema definitions related to the project's use cases.
*   `tests/`: Directory holding unit and integration tests for the core logic (e.g., `test_engine.c`).

## License

[Insert License Information Here]