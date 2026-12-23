# CN OS

CN OS is a 32-bit x86 hobby kernel written from scratch in C and Assembly, with no external libraries. It boots from a GRUB ISO or directly in QEMU, plays a Matrix-style boot animation, and drops you into its own hacker-themed shell.

![CN OS boot animation](boot.gif)

## About

This project was built to learn how an operating system works at the lowest level. There is no `printf`, no `malloc` and no standard library underneath it: text output, keyboard input, timing and the shell are all implemented in the kernel itself.

The code is small enough to read in one sitting. The on-screen text and code comments are in Indonesian.

## Features

- Multiboot compliant, so it boots with GRUB or QEMU
- Animated boot screen with code rain, logo reveal and loading bar
- Colored text output written directly to VGA memory
- Interrupt and CPU exception handling, with a kernel panic screen
- 100 Hz system timer
- PS/2 keyboard driver (US layout)
- Interactive shell with 11 commands

## Quick start (Windows)

No compiling needed, because a prebuilt `kernel.elf` is included.

1. Install [QEMU](https://www.qemu.org/download/).
2. Open Command Prompt in this folder and run:

```
"C:\Program Files\qemu\qemu-system-i386.exe" -kernel kernel.elf
```

In PowerShell, put `&` and a space before the command.

Press any key to skip the boot animation, then type `help`.

## Build from source

On Ubuntu or WSL:

```
sudo apt update
sudo apt install build-essential gcc-multilib qemu-system-x86
make clean
make run
```

`make` builds `kernel.elf`. `make run` builds it and starts QEMU.

## Create a bootable ISO

**1. Install the ISO tools**

```
sudo apt install grub-pc-bin grub-common xorriso mtools
```

**2. Build the kernel**

```
make clean
make
```

**3. Prepare the ISO contents**

```
mkdir -p /tmp/iso/boot/grub
cp kernel.elf /tmp/iso/boot/
printf 'set timeout=2\nmenuentry "CN OS" {\n  multiboot /boot/kernel.elf\n  boot\n}\n' > /tmp/iso/boot/grub/grub.cfg
```

**4. Create the ISO**

```
grub-mkrescue -d /usr/lib/grub/i386-pc -o cn-os.iso /tmp/iso
```

**5. Run it in QEMU**

On Linux:

```
qemu-system-i386 -cdrom cn-os.iso
```

On Windows:

```
"C:\Program Files\qemu\qemu-system-i386.exe" -cdrom cn-os.iso
```

The GRUB menu appears for about two seconds, then CN OS starts.

## Shell commands

| Command | Description |
|---|---|
| `help` | List all commands |
| `info` | Show CPU, memory and uptime |
| `matrix` | Code rain, press any key to stop |
| `hack` | Movie-style hacking effect (simulation only) |
| `logo` | Show the logo |
| `echo TEXT` | Print text |
| `uptime` | Show how long the kernel has been running |
| `clear` | Clear the screen |
| `crash` | Trigger a kernel panic by dividing by zero |
| `reboot` | Restart |
| `mati` | Power off (QEMU only) |

## How it boots

1. GRUB or QEMU finds the Multiboot header and loads the kernel at 1 MB.
2. `boot.S` sets up the stack and the GDT, then calls `kernel_main()`.
3. `kernel.c` sets up the IDT, the interrupt controller and the timer.
4. The boot animation plays, then the shell waits for keyboard input.

## Project structure

| File | Purpose |
|---|---|
| `boot.S` | Entry point: stack, GDT and interrupt stubs |
| `kernel.c` | Screen, interrupts, timer, keyboard, animation and shell |
| `linker.ld` | Memory layout, starting at 1 MB |
| `Makefile` | Build and run commands |
| `kernel.elf` | Prebuilt kernel, ready to run |

To add a shell command, add an `else if` to the `jalankan()` function in `kernel.c`, then run `make run`.

## Roadmap

- [ ] Command history and clock
- [ ] Snake game
- [ ] Memory management (paging and `malloc`)
- [ ] Simple in-memory filesystem
- [ ] Multitasking

## Limitations

CN OS is a learning project, not a daily-use operating system. It has been tested in QEMU only, not on real hardware. It requires legacy BIOS boot, so it does not start on UEFI-only machines.
