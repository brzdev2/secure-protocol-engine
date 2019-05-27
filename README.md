# secure-protocol-engine

A set of low-level drivers and cryptographic modules for secure, high-speed system communication and protocol handling across dedicated hardware interfaces.

The `secure-protocol-engine` repository provides the foundational logic, drivers, and cryptographic primitives necessary to implement secure and high-performance communication across specialized hardware interfaces. It serves as the core layer for establishing secure system communication and protocol handling.

## Features

*   **Secure Communications:** Implementation of protocols designed to ensure encrypted and authenticated data transfer.
*   **Low-Level Drivers:** Modules dedicated to interacting with dedicated hardware interfaces and peripheral devices.
*   **Cryptographic Modules:** Integrated support for cryptographic operations and compatibility, facilitating secure state management and digital signing.
*   **Protocol Handling:** Core client and protocol stack implementation for high-speed system messaging.
*   **Hardware Abstraction:** Interfaces developed for driver management and control (e.g., memory export, register mapping).

## Modules Overview

The engine is built from a collection of specialized modules responsible for different facets of the secure system implementation:

*   **Protocol Stack:** Implementations handling secure protocol exchange (e.g., `dsi_protocol.c`, `protocol_client.c`).
*   **Security Operations:** Core cryptographic drivers, signing functionalities, and feature definitions (e.g., `spdm_secured.c`, `mldsa_sign.c`, `crypto_compat.h`).
*   **Hardware Drivers:** Low-level drivers for specific interfaces, buses, and chipsets (e.g., `wmbus_apator_drivers.c`, `exi_driver.c`, `pma_regmap.h`).
*   **System Definitions:** Structures and enumerations defining the operational context and system state (e.g., `enums.c`, `context_defs.c`).

## Setup

To build and configure this framework, foundational infrastructure configuration via Terraform is provided.

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/brzdev2/secure-protocol-engine.git
    cd secure-protocol-engine
    ```

2.  **Initialize Infrastructure (Optional):**
    The `main.tf` file is configured for initializing required infrastructure targets.

    *(Specific setup depends on target hardware dependencies, typically involving containerization or hardware declaration)*

3.  **Compile and Integrate:**
    The C modules within the `src/` directory are compiled alongside the necessary linker steps to interface drivers and protocol handlers with the underlying hardware.