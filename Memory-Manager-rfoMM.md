# Memory Management (`rfoMM`) - v0.20

`rfoMM` (The rfo Memory Manager) is the foundational Memory Management Library for Project Nebula.

## Introduction
`rfoMM.bas` (v0.20) provides essential structured memory management for RFO BASIC! data structures (Bundles, Lists). It solves the ambiguity of RFO BASIC!'s numeric pointer system by introducing unique, string-based Memory Addresses (`MM_ADDRESS$`), allowing for safer and more robust data management.

[[Full Documentation](https://github.com/getXzooted/Nebula/blob/e9dd7b703722cdf864612570d1a4c83a82604708/PROJECTS/rfoMM/DOCS/FULL_DOCUMENTATION.pdf)]
[[API Cheat Sheet](https://github.com/getXzooted/Nebula/blob/e9dd7b703722cdf864612570d1a4c83a82604708/PROJECTS/rfoMM/DOCS/API_CHEAT_SHEET.pdf)]
[[Changelog](https://github.com/getXzooted/Nebula/blob/e9dd7b703722cdf864612570d1a4c83a82604708/PROJECTS/rfoMM/DOCS/CHANGELOG.md)]

## Core Concepts

* **The `MM_ADDRESS$` System:**
    * Replaces overlapping numeric RFO BASIC! IDs with unique string identifiers (e.g., "rfoMM(1)").
    * Each `MM_ADDRESS$` unambiguously identifies a specific structure instance and its type.
    * Use `MM_POINTER(MM_ADDRESS$)` to get the underlying numeric RFO BASIC! pointer when needed.

* **Supported Data Types (v0.20):** "B" (Bundle), "SL" (String List), "NL" (Numeric List), "C" (Class Bundle), "O" (Object Bundle).

* **Lifecycle Management:**
    * `MM_DELETE(MM_ADDRESS$)` removes the address from tracking, clears the RFO BASIC! structure, and makes its numeric pointer available for recycling.
    * `MM_CREATE$(type$)` reuses recycled pointers when available, promoting efficient resource use.

## Getting Started with `rfoMM` (Standalone or within Nebula)

1.  **Include the Library:**
    ```basic
    INCLUDE rfoMM.bas
    ```
2.  **Initialize `rfoMM`:** This MUST be called once before any other `rfoMM` functions.
    ```basic
    MM_INIT()
    ```
3.  **Manage Structures:** Use functions like:
    * `MM_CREATE$(type$)`: Creates a managed structure, returns its `MM_ADDRESS$`.
    * `MM_LOAD$(struct_id, type$)`: Brings an existing RFO structure under `rfoMM` management.
    * `MM_TYPE$(MM_ADDRESS$)`: Gets the type of a managed structure.
    * `MM_EXISTS(MM_ADDRESS$)`: Checks if an address is managed.
    * `MM_DELETE(MM_ADDRESS$)`: Deletes/recycles a managed structure.
    * `MM_KEYS$(MM_ADDRESS$)`: Gets bundle keys as a new managed list.

Refer to the [[API Cheat Sheet](https://github.com/getXzooted/Nebula/blob/e9dd7b703722cdf864612570d1a4c83a82604708/PROJECTS/rfoMM/DOCS/API_CHEAT_SHEET.pdf)] for a quick function reference or the [[Full Documentation](https://github.com/getXzooted/Nebula/blob/e9dd7b703722cdf864612570d1a4c83a82604708/PROJECTS/rfoMM/DOCS/FULL_DOCUMENTATION.pdf)] for complete details.
