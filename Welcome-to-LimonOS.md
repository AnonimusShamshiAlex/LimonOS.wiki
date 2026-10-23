Welcome to the LimonOS wiki!
# Welcome to the LimonOS Wiki!

LimonOS is a unique, custom-built 64-bit monolithic kernel written from scratch in C and Assembly for x86_64. It is **not** a Linux or Unix kernel.

This wiki serves as the main documentation hub for the project.

## 📖 Table of Contents

*   **[Architecture Overview](Architecture-Overview)** - Learn about the Ring 0 setup, memory management, and boot process.
*   **[Networking & Cryptography](Networking-and-TLS)** - Details about the custom e1000 driver, TCP/IP stack, and hand-written TLS 1.3.
*   **[Building and Running](Building-and-Running)** - How to compile LimonOS using WSL and run it in a VM.
*   **[Graphics & UI](Graphics-and-UI)** - Information about the Orchard window manager and Zest terminal.

## 🚀 Current Status

LimonOS is in very early, active development (started just a few days ago). It currently features:
*   True 64-bit Long Mode.
*   Custom physical page manager and heap (`kmalloc`/`kfree`).
*   Custom network stack (Ethernet -> ARP -> IP -> TCP -> DNS).
*   Hand-written TLS 1.3 (SHA-256, AES-GCM, X25519) capable of HTTPS requests.
*   A graphical framebuffer interface with windowing.

## 🔗 Links
*   [GitHub Repository](https://github.com/AnonimusShamshiAlex/LimonOS)
*   If you want to contribute or have questions, feel free to open an Issue!

![alt](https://github.com/AnonimusShamshiAlex/LimonOS/raw/main/src/7.jpg)

![alt](https://github.com/AnonimusShamshiAlex/LimonOS/raw/main/src/4.jpg)

![alt](https://github.com/AnonimusShamshiAlex/LimonOS/raw/main/src/6.jpg)