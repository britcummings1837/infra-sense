# infra-sense

A system framework focused on real-time sensor data processing, state management, and network protocol handling.

infra-sense provides a comprehensive architecture for managing complex, multi-source data streams by integrating real-time state engines, sophisticated network protocol communication, and specialized utility modules for spatial awareness, string processing, and platform interaction.

## Features

*   **Real-Time State Management:** Core engine components handle real-time sensor data and maintain complex system states, utilizing state fusion and observer patterns to provide unified views.
*   **Network Protocol Handling:** Implements dedicated modules for network communication, including HTTP parsing and local stream acceptor services, critical for integrating external data feeds.
*   **Spatial and Sensor Mathematics:** Includes specialized modules for geometric and sensor data processing, such as GNSS sensor mathematics and Bounding Box (m\_bbox) calculations.
*   **Platform and Input Layer:** Provides platform-specific abstractions for input handling, timers, and graphical integration, facilitating cross-platform execution and device interaction.
*   **Advanced Parsing and Utility:** Features custom text and data processors, including lexing modules, string scanners, and data validation routines, enabling efficient stream interpretation.
*   **Modular Architecture:** Designed as a stateful framework where core operational state and utility functions are decoupled, ensuring scalable and manageable development.

## Architecture Overview

The `infra-sense` framework is designed around several key interconnected subsystems:

**Core Services:**
The heart of the system resides in the core structure, managing vital operational data and service routing:
*   **State Fusion Core:** Manages the unified and persistent state of the system.
*   **Workspace Observer:** Responsible for monitoring changes in the workspace and updating relevant state.
*   **Reactor Service State:** Manages the live operational status of various reactive services.

**Network Management:**
Modules dedicated to external communication and protocol interpretation:
*   **HTTP Parser:** Handles structured data transfer over HTTP protocols.
*   **Local Stream Acceptor Service:** Manages connections for receiving real-time data streams.
*   **Network Protocol Guide:** Defines the handling of various communication protocols across the system.

**Utility Modules:**
Specialized tools designed for data transformation and physical/spatial calculation:
*   **Sensor Mathematics:** Handles computations derived from physical sensors (e.g., GNSS).
*   **Lexical/String Processing:** Modules for scanning, lexing, and manipulating string data and identifying numerical bounds.
*   **Platform Abstraction:** Layers allowing interaction with specific operating system primitives, console input, and window management.

## Setup

This repository utilizes C++ implementations and requires a compatible build environment capable of handling typical cross-platform operations (compilers like GCC or Clang are typically recommended). Integration requires linking the core logic with platform-specific implementations.

*Note: Specific compilation commands and external dependencies depend on the exact build target specified by the project maintainers.*