# Mini-OS

Mini-OS is a lightweight 32-bit operating system built entirely from scratch using Assembly and C.  
It includes a custom bootloader, kernel, keyboard driver, graphics support, a simple filesystem, a command shell, and even a built-in **Snake game**.

This project is created for learning operating system development, low-level programming, graphics programming, and hardware interaction.

---

## 🚀 Features
- Custom bootloader (`boot.asm`)
- 32-bit protected-mode kernel written in C
- Interrupt Descriptor Table (IDT)
- ISR & IRQ handling (`isr.asm`, `idt.c`)
- Low-level port I/O (`io.c`)
- **Keyboard driver (mouse removed)**
- VGA text mode & VBE graphics support
- Basic filesystem structure
- Boot menu UI
- Command shell
- **Snake game (graphics-based)**
- Easily runnable with **QEMU**

---

## 🐍 Snake Game
Mini-OS includes a custom-built **Snake game** that runs directly inside the OS using keyboard input and graphics mode.

### Snake Game Features:
- Smooth movement  
- Score system  
- Random food placement  
- Collision detection  
- Uses VBE/VGA graphics  
- Runs without any external libraries  

---

## 📁 Project Structure
```myos/
│
├── makefile # Build + run commands
├── bin/ # Compiled binaries
│ ├── boot.bin
│ ├── kernel.bin
│ └── *.o
│
└── src/
├── boot.asm # Bootloader
├── isr.asm # Interrupt service routines
├── linker.ld # Linker script
├── kernel.c # Kernel entry
├── boot_menu.c/h # Boot menu UI
├── commands.c/h # Shell commands
├── filesystem.c/h # Basic filesystem logic
├── graphics.c/h # VBE / VGA graphics
├── idt.c/h # Interrupt descriptor table
├── io.c/h # Port I/O
├── snake.c/h # Snake game
└── drivers/
└── keyboard.c/h # Keyboard driver


```

## 🛠️ Build & Run

### Requirements
Install:
- `i686-elf-gcc` (cross compiler)
- `nasm`
- `make`
- `qemu-system-x86_64`

### Build
 bash
- make
- Run in QEMU
- make run

### 🧠 Concepts Used

  - BIOS boot process
  - Real mode → Protected mode switch
  - GDT / IDT setup
  - Keyboard hardware scanning
  - VGA text mode
  - VBE framebuffer graphics
  - Interrupt handling
  - Linker scripts
  - Assembly + C integration
  - Game logic inside a kernel

### 💻 Shell Commands
(Some examples depending on your implementation)
- help
- clear
- version
- reboot
- snake → Launch Snake game
- Other commands from commands.c

### 🎯 Purpose of This Project

This OS was built to understand:
   - How a computer boots
   - How kernels interact with hardware
   - How interrupts and drivers work
   - Low-level graphics programming
   - Building games/apps inside an OS environment
